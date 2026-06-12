# Research: sources/linux/drivers/leds/simatic/Kconfig

## Purpose
This Kconfig file defines Siemens SIMATIC IPC LED driver options for legacy I/O-port LEDs and newer GPIO-backed LED variants.

## Important APIs/Data Structures
The selectable symbols are `LEDS_SIEMENS_SIMATIC_IPC`, `LEDS_SIEMENS_SIMATIC_IPC_APOLLOLAKE`, `LEDS_SIEMENS_SIMATIC_IPC_F7188X`, and `LEDS_SIEMENS_SIMATIC_IPC_ELKHARTLAKE`. The options are tristate and describe the module names used by the matching source files.

## Control Flow
Configuration starts with the generic SIMATIC IPC LED driver, which defaults to enabled when `SIEMENS_SIMATIC_IPC` and `LEDS_CLASS` are present. The GPIO platform variants default to the generic SIMATIC LED setting and add their own GPIO/pinctrl controller requirements.

## Dependencies
The legacy driver depends on `LEDS_CLASS` and `SIEMENS_SIMATIC_IPC`. Apollo Lake and Elkhart Lake GPIO variants depend on `LEDS_GPIO`, the matching Intel pinctrl driver (`PINCTRL_BROXTON` or `PINCTRL_ELKHARTLAKE`), and `SIEMENS_SIMATIC_IPC`. The F7188x variant depends on `LEDS_GPIO`, `GPIO_F7188X`, and `SIEMENS_SIMATIC_IPC`.

## Integration Points
The file feeds `drivers/leds/simatic/Makefile`, platform devices emitted by the SIMATIC IPC platform layer, the generic LED class, the `leds-gpio` platform driver, and board-specific GPIO lookup tables in the implementation files.

## Risks
Selecting a GPIO variant without the correct GPIO controller driver prevents probe from resolving lookup-table GPIOs. The GPIO variants default to the legacy SIMATIC LED symbol, so configuration changes can unexpectedly build multiple platform-specific modules when their dependencies are present.

## Test/Build Signals
Kconfig validation is visible through successful menu selection and generated `CONFIG_LEDS_SIEMENS_SIMATIC_IPC*` symbols. Build signals are the corresponding objects in the simatic Makefile and module names `simatic-ipc-leds`, `simatic-ipc-leds-gpio-apollolake`, `simatic-ipc-leds-gpio-f7188x`, and `simatic-ipc-leds-gpio-elkhartlake`.
