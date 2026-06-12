# Research: sources/linux/drivers/leds/leds-lp5521.c

## Purpose
`leds-lp5521.c` provides chip-specific configuration for the LP5521 three-channel LED engine while delegating common LED registration, firmware loading, brightness, and engine handling to `leds-lp55xx-common`.

## Important APIs/Data Structures
The key object is `struct lp55xx_device_config lp5521_cfg`, which supplies register addresses, reset/enable values, max channel count, callbacks, and device attribute group. LP5521-specific callbacks include `lp5521_post_init_device()`, `lp5521_run_engine()`, and `lp5521_selftest()`.

## Control Flow
The common `lp55xx_probe()` invokes the config callbacks. Post-init performs a dummy read of the red current register to verify reset, sets direct mode, configures clock/charge pump, zeroes RGB PWM registers, and sets engines runnable. Running an engine either stops and returns to direct mode or calls the common run helper and waits. Selftest checks external-clock status when requested.

## Dependencies
The file depends on I2C, LP55xx shared common code, firmware support, platform data/Device Tree parsing through common helpers, mutexes, and LED engine sysfs macros.

## Integration Points
It binds to I2C ID `lp5521` and compatible `national,lp5521`. It exposes engine mode/load sysfs attributes and `selftest` via the common framework. The object is built from `CONFIG_LEDS_LP5521`.

## Risks
Most behavior is in `leds-lp55xx-common`, so this file's correctness depends on config fields matching LP5521 register layout. The dummy reset-read requirement is platform-sensitive. External clock validation only matters when platform data requests external clock mode.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP5521` maps to `leds-lp5521.o`. Tests should cover post-init register sequence, internal versus external clock config, direct-mode stop behavior, firmware engine loading through common callbacks, and `selftest` output.
