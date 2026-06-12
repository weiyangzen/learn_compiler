# Research: sources/linux/drivers/leds/leds-lm355x.c

## Purpose
`leds-lm355x.c` drives TI LM3554/LM3556 flash LED chips, exposing flash, torch, and indicator LED class devices.

## Important APIs/Data Structures
`struct lm355x_chip_data` owns three LED class devices, platform data, regmap, mutex, last fault flags, and a per-chip register descriptor table. `struct lm355x_reg_data` abstracts register number, mask, and shift for each logical register across LM3554 and LM3556.

## Control Flow
Probe requires I2C functionality and platform data, selects the register table by I2C ID, initializes regmap and chip pin configuration, then registers flash, torch, and indicator LED class devices. Brightness callbacks lock the chip and call `lm355x_control()` with the requested mode. Control reads/prints fault flags, maps brightness zero to shutdown, writes brightness bits for torch/flash/indicator, handles external pin modes, and updates the operation-mode register. LM3556 indicator exposes a `pattern` sysfs store to write predefined blink registers.

## Dependencies
The driver depends on I2C, regmap, LM355x platform data, LED class registration, sysfs attribute groups, and mutex serialization.

## Integration Points
It binds to I2C IDs from the LM355x platform-data header. LED names are fixed as `flash`, `torch`, and `indicator`, with default triggers for flash/torch. The object is built from `CONFIG_LEDS_LM355x`.

## Risks
It is platform-data only and supports two chips through parallel register tables, so descriptor mistakes affect mode writes. External pin modes intentionally set opmode back to shutdown after programming brightness, which can surprise users expecting immediate light output. Error unwinding is manual across three LED registrations.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM355x` maps to `leds-lm355x.o`. Tests should cover both chip IDs, missing platform data, fault flag reporting, all three brightness modes, external pin configurations, LM3556 pattern sysfs writes, and registration unwind.
