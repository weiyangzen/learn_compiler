# Research: sources/linux/drivers/leds/leds-lp8501.c

## Purpose
This file implements the TI LP8501 nine-channel LED controller as a thin chip-specific wrapper around the LP55xx common driver. It contributes LP8501 register definitions, initialization policy, engine run/stop behavior, match tables, and an I2C driver declaration.

## Important APIs/Data Structures
The key object is `lp8501_cfg`, a `struct lp55xx_device_config` that maps LP8501 enable, op-mode, status, reset, program-memory, PWM, and current registers. `lp8501_post_init_device()` enables the chip, configures clock source, charge-pump mode, auto-increment, power save, PWM power save, and per-output power selection. `lp8501_run_engine()` implements the chip-specific start/stop callback by calling shared LP55xx helpers.

## Control Flow
The I2C core matches `"ti,lp8501"` or `"lp8501"` and invokes `lp55xx_probe()` with `lp8501_cfg` as match data. During common initialization, reset and detection run first, then `lp8501_post_init_device()` writes enable/config/power registers. LED class registration, current attributes, firmware loading, program-memory writes, and engine sysfs are inherited from the common LP55xx layer. Stopping an engine stops all LP8501 engines and turns off channels; starting delegates to `lp55xx_run_engine_common()`.

## Dependencies
The driver depends on the LP55xx common implementation, I2C, firmware, LED class, mutex support through the common layer, OF matching, and `linux/platform_data/leds-lp55xx.h`. The `pwr-sel`, `clock-mode`, and charge-pump settings come from platform data or common DT parsing.

## Integration Points
Integration is almost entirely through `lp55xx_device_config`. `lp55xx_probe()` consumes the config, and LP55xx sysfs/LED class users see the common LP55xx interface. Device tree compatible `"ti,lp8501"` selects the same config as the I2C ID table.

## Risks
The driver assumes the common LP55xx register mode/exec bit-shift defaults match LP8501 because `.shift` fields are left at zero. Power selection is written through only two mask bits, so bad platform data can silently truncate policy. Engine stop stops all engines rather than only the selected one, which is intentional here but important for users expecting per-engine isolation.

## Test/Build Signals
Build signals include successful linkage against LP55xx common exported symbols and registration of `lp8501_driver`. Runtime signals include `"Programmable led chip found"` from common probe, working current/brightness writes, successful program loading by firmware name, and stable behavior when toggling engine run sysfs.
