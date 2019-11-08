The easiest way to store yii2 event handlers is store configuration centralized.

I'm using "yii2 advanced template"

Add new component to common configuration file: common\config\main.php 

```PHP
'components' => [
    'handlersManager' => require 'handlers.php',
....
]
```

Create new file handlers.php inside common\config directory

Put following config as template in to handlers.php

```PHP
use common\components\HandlersManager;
use frontend\models\Content;

return [
    'class' => HandlersManager::class,
    'handlers' => [
        Content::EVENT_AFTER_FIND => [
            [Content::class, 'testEvent']
        ]
    ]
];
```

Next step - create HandlersManager.php with following content

```PHP
namespace common\components;

use yii\base\Component;
use yii\base\Event;

/**
 * Class HandlersManager
 *
 * @package common\components
 */
class HandlersManager extends Component
{
    /**
     * Handlers array from config
     *
     * @var array
     */
    public $handlers = [];

    /**
     * @inheritDoc
     */
    public function init(): void
    {
        parent::init();
        $this->attachHandlers();
    }

    /**
     * Attach handlers on events
     */
    private function attachHandlers(): void
    {
        foreach ($this->handlers as $event => $eventConfig) {
            foreach ($eventConfig as $handler) {
                Event::on($handler[0], $event, $handler);
            }
        }
    }
}
```
I defined handler for event 'EVENT_AFTER_FIND' in class Content. You can use you class, add handler method for defined event. In our case testEvent($event){} in class Content

```PHP
public static function testEvent($event)
{
    var_dump($event);
}
```

And last one - make our handlersManager component load automatically on system boot

```PHP
'bootstrap' => [
    'handlersManager',
],
```