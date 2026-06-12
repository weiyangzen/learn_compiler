# Research: sources/linux/drivers/leds/leds-lp5569.c

## Purpose
This file implements the TI LP5569 nine-channel programmable LED engine as an I2C driver. It supplies the LP5569-specific register map, post-reset initialization, program-engine setup, LED fault self-test support, and sysfs attributes layered on top of the shared LP55xx common driver.

## Important APIs/Data Structures
The central object is `lp5569_cfg`, a `struct lp55xx_device_config` consumed by `lp55xx_probe()` and `lp55xx_remove()`. It maps LP5569 register addresses for enable, op mode, execute control, PWM, current, program memory, master faders, and LED control. `lp5569_run_engine()` bridges the generic engine API to LP5569 behavior, while `lp5569_post_init_device()` performs chip configuration. The file also creates LP55xx macro-generated sysfs attributes for engine mode/load/LED muxing, master faders, master_fader_leds, and a read-only `selftest`.

## Control Flow
Probe is delegated to `lp55xx_probe()` through `lp5569_driver`; match data provides `lp5569_cfg`. After the common layer resets and detects the chip, `lp5569_post_init_device()` programs charge-pump and clock settings, enables the chip, waits for startup completion, and calls `lp5569_init_program_engine()`. That helper writes each engine start address, loads a precompiled mux program into each engine program page, starts the engines briefly, checks interrupt/status bits, and stops all engines. Runtime brightness and current changes go through shared LP55xx callbacks. Firmware loading and per-engine execution also use the common LP55xx program-memory path.

## Dependencies
The driver depends on I2C, firmware loading, the LED class, LP55xx platform data and DT bindings, `linux/bitfield.h`, `read_poll_timeout()`, and the local `leds-lp55xx-common.h` helpers. It matches `"ti,lp5569"` DT nodes and `"lp5569"` I2C IDs.

## Integration Points
The source integrates tightly with `leds-lp55xx-common.c`: common probe/remove, LED registration, multicolor support, firmware loading, engine sysfs plumbing, I2C register helpers, and device-tree parsing all live there. Device-tree properties such as clock mode and charge-pump mode affect LP5569 initialization. User space interacts through LED class devices and the additional LP55xx engine/master-fader/selftest sysfs files.

## Risks
The self-test paths temporarily force charge-pump modes, currents, and PWM values across all configured LEDs; failures during the sequence still rely on cleanup writes to restore a usable state. The short-test update call uses the open-test mask argument with the short-test value, so register bit masking should be reviewed carefully against the datasheet. Program-engine initialization assumes the precompiled mux programs and expected status bits are correct for all LP5569 hardware variants. Since fault reporting indexes logical configured channels into a fixed nine-entry fault array, invalid or duplicate channel configuration can mislead diagnostics.

## Test/Build Signals
Build coverage comes from compiling this I2C module with LP55xx common support and validating `module_i2c_driver(lp5569_driver)`. Runtime signals include successful device detection, absence of `"could not configure LED engine"` errors, functional LED class brightness/current writes, firmware pattern loading through engine sysfs, and `selftest` returning `OK` or channel-specific fault lines.
