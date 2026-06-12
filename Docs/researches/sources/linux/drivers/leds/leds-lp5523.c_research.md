# Research: sources/linux/drivers/leds/leds-lp5523.c

## Purpose
`leds-lp5523.c` provides LP5523/LP55231 chip-specific support for the LP55xx LED engine framework, including nine channels, engine mux programming, master faders, and selftest.

## Important APIs/Data Structures
`lp5523_cfg` is a `struct lp55xx_device_config` containing register addresses for op mode, exec, engine busy, reset, enable, program memory, LED PWM/current/control, master faders, page count, max channels, callbacks, and attributes. LP5523-specific callbacks include `lp5523_post_init_device()`, `lp5523_init_program_engine()`, `lp5523_run_engine()`, and `lp5523_selftest()`.

## Control Flow
Post-init enables the chip, waits for startup, writes config with charge-pump mode, enables all LED outputs, and initializes the program engines. Engine initialization programs fixed start pages and writes small mux setup programs for each engine, runs them briefly, checks engine status bits, then stops all engines. Runtime engine start/stop delegates to common helpers and turns off channels on stop. Selftest checks external clock if requested, measures VDD, then measures enabled LED channels for open/short indications and reports per-LED failures.

## Dependencies
The driver depends on LP55xx common code, I2C, firmware support, platform data/Device Tree through common probe, mutex locking, and LED engine sysfs macros.

## Integration Points
It binds to I2C IDs `lp5523` and `lp55231`, and compatibles `national,lp5523` and `ti,lp55231`. It exposes engine mode/load/LED mux attributes, master fader controls, and `selftest`. The object is built from `CONFIG_LEDS_LP5523`.

## Risks
The fixed engine memory layout and hard-coded mux programs must match LP5523 hardware. Selftest iterates platform channel configuration and manipulates PWM/current registers, so it can visibly drive LEDs and depends on valid channel numbering. A failed engine status check returns `-1` rather than a symbolic errno.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP5523` maps to `leds-lp5523.o`. Tests should cover program-engine initialization status, engine stop/start, selftest pass/failure paths, master fader attributes, and compatibility with both LP5523 IDs.
