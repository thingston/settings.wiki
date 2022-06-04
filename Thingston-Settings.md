A simple but effective read-only settings package for PHP 8.1.
# Basic Usage
```php
<?php
use Thingston\Settings\Settings;

$settings = new Settings([
    'foo' => 'bar',
    'baz' => 'bee',
]);

if ($settings->has('foo')) {
    $foo = $settings->get('foo');
}
```
> Settings keys MUST be a non-empty string.

> Settings values may contain:
> * Scalar values (string, integer, double, boolean)
> * Arrays
> * Other instances of SettingsInterface.