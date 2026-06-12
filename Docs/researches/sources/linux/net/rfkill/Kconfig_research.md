# Research: sources/linux/net/rfkill/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the Linux RF switch subsystem, optional LED trigger support, optional input hotkey support, and the generic GPIO rfkill driver.

## Important APIs and Data Structures
- `menuconfig RFKILL` controls the core rfkill subsystem and module named `rfkill`.
- `config RFKILL_LEDS` enables LED trigger integration when LED triggers are available.
- `config RFKILL_INPUT` enables input-layer hotkey/switch integration.
- `config RFKILL_GPIO` builds the generic GPIO-controlled rfkill platform driver.

## Control Flow
Kconfig has selection flow rather than runtime flow. Enabling `RFKILL` makes the subsystem available. `RFKILL_LEDS` defaults to enabled when dependencies allow it. `RFKILL_INPUT` defaults on unless `EXPERT` changes visibility. `RFKILL_GPIO` remains off by default and depends on rfkill plus GPIO library support or compile testing.

## Dependencies
The core depends on no explicit symbol in this file beyond normal kernel infrastructure. LED support depends on `LEDS_TRIGGERS` compatibility with built-in/module state. Input support depends on `INPUT` compatibility. GPIO support depends on `GPIOLIB` or `COMPILE_TEST`.

## Integration Points
The options directly control objects in `net/rfkill/Makefile`: `core.o`, optional `input.o`, and optional `rfkill-gpio.o`. C source files use `CONFIG_RFKILL_LEDS`, `CONFIG_RFKILL_INPUT`, and ACPI/OF/GPIO symbols to include feature-specific code.

## Risks
Dependency expressions must prevent invalid built-in/module combinations, especially for LED and input support. Defaulting `RFKILL_INPUT` on changes behavior by allowing input devices to toggle global rfkill state. GPIO rfkill requires correct firmware descriptions at runtime despite compile-time enablement.

## Test and Build Signals
Build matrix signals include `RFKILL=y/m`, with and without `RFKILL_INPUT`, with LED triggers built in or modular, and `RFKILL_GPIO=m/y` under GPIO or `COMPILE_TEST`. Runtime signals are the presence of `/dev/rfkill`, rfkill class devices, input hotkey behavior, LED triggers, and platform GPIO rfkill devices when configured.
