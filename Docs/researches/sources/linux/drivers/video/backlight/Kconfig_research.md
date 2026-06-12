# Research: sources/linux/drivers/video/backlight/Kconfig

## Purpose
This Kconfig file defines the Backlight and LCD device support menu. It exposes the LCD class, backlight class, and a large collection of panel/backlight driver symbols with their bus, architecture, MFD, GPIO, LED, PWM, and regmap dependencies.

## Important APIs and Data Structures
The central symbols are `LCD_CLASS_DEVICE` and `BACKLIGHT_CLASS_DEVICE`; most driver symbols are visible only inside their respective `if` blocks. Notable entries represented in this work item include `LCD_AMS369FG06`, `BACKLIGHT_AW99706`, `BACKLIGHT_APPLE`, `BACKLIGHT_APPLE_DWI`, `BACKLIGHT_ADP5520`, `BACKLIGHT_ADP8860`, `BACKLIGHT_ADP8870`, `BACKLIGHT_88PM860X`, `BACKLIGHT_AAT2870`, `BACKLIGHT_AS3711`, `BACKLIGHT_BD6107`, and `BACKLIGHT_ARCXCNN`.

## Control Flow
Kconfig first exposes low-level LCD support and its panel drivers. It then exposes low-level backlight support and its hardware-specific drivers. Driver options constrain availability with `depends on`, add implicit prerequisites with `select`, and document module names in help text.

## Dependencies
Dependencies span `SPI`, `I2C`, `GPIOLIB`, `PWM`, `OF`, `LEDS_CLASS`, `NEW_LEDS`, platform architectures, and MFD providers such as `PMIC_ADP5520`, `MFD_88PM860X`, `MFD_AAT2870_CORE`, `MFD_AS3711`, and others. Some options allow `COMPILE_TEST`.

## Integration Points
Symbols here feed `drivers/video/backlight/Makefile`. `BACKLIGHT_CLASS_DEVICE` gates the core class and most backlight drivers; `LCD_CLASS_DEVICE` gates panel-oriented LCD controls. Selected support such as `REGMAP_I2C` or `LEDS_CLASS` ensures companion subsystems are linked.

## Risks
Overbroad `select` use can force dependencies that are not otherwise configured, while missing `depends on` can expose drivers on unsupported buses. Because many drivers rely on platform data or specific MFD cells, enabling a symbol does not guarantee probe success.

## Test and Build Signals
Signals include `menuconfig` visibility checks, allmodconfig builds, compile-test coverage for `COMPILE_TEST`-enabled drivers, and object inclusion matching `backlight/Makefile`. Per-driver module names in help text should match built objects.
