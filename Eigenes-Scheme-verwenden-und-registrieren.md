#### Eigene scheme class schreiben und im Projekt-AddOn ablegen

```php
<?php

class my_yrewrite_scheme extends rex_yrewrite_scheme
{
    
}
```

#### In der boot.php Datei des Projekt-AddOns dann das scheme registrieren

**bis Version <= 1.0-beta1**

```php
<?php
rex_extension::register('PACKAGES_INCLUDED', function (rex_extension_point $ep) {
    rex_yrewrite::setScheme(new my_yrewrite_scheme());
}, rex_extension::EARLY);

```

**ab Version > 1.0-beta1** wird der EP nicht mehr benötigt

```php
<?php
rex_yrewrite::setScheme(new my_yrewrite_scheme());

