# Research: sources/linux/drivers/leds/leds-lp5562.c

## Purpose
`leds-lp5562.c` provides LP5562-specific support for the LP55xx common LED engine framework, covering four RGBW channels, direct PWM brightness, predefined patterns, and engine mux control.

## Important APIs/Data Structures
`lp5562_cfg` is the `struct lp55xx_device_config` passed to the common probe. It supplies reset/enable/opmode/program-memory registers, max channel count, current and brightness callbacks, run-engine callback, firmware callback, and device attributes. Channel-specific static register arrays map RGBW channels to PWM/current registers.

## Control Flow
Post-init sets direct control mode, configures clock/power-save bits, zeros RGBW PWM registers, and maps LEDs to register PWM control. Brightness callbacks write the selected channel PWM registers under the common chip lock; multicolor brightness writes each sub-LED's channel brightness. Running engines stops by restoring default enable, stopping engines, selecting PWM, and direct mode; starting delegates to common engine run. The `led_pattern` sysfs store loads predefined RGB pattern programs into three engines and runs them. The `engine_mux` sysfs store selects RGB or W routing for the current engine.

## Dependencies
The file depends on LP55xx common code, I2C, firmware support, platform data/Device Tree parsing through common probe, mutex guard helpers, and LED engine sysfs support.

## Integration Points
It binds to I2C ID `lp5562` and compatible `ti,lp5562`. Device attributes `led_pattern` and `engine_mux` integrate with common LP55xx engine state. The object is built from `CONFIG_LEDS_LP5562`.

## Risks
Predefined pattern mode requires valid platform pattern data and checks only per-channel program size against one page. `engine_mux` depends on the current `chip->engine_idx`; invalid engine selection rejects W routing. Direct and engine modes share registers, so stop paths must restore PWM mode before class brightness is meaningful.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP5562` maps to `leds-lp5562.o`. Tests should cover RGBW direct brightness, multicolor channel writes, predefined pattern bounds and loading, engine mux values `RGB`/`W`, stop-to-direct-mode restoration, and common firmware callback integration.
