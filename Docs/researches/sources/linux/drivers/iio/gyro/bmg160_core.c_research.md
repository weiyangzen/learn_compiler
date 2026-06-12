# Research: sources/linux/drivers/iio/gyro/bmg160_core.c

## Purpose
This file implements the shared IIO core for Bosch BMG160-compatible gyroscopes, including BMI055 and BMI088 gyro parts. It handles chip initialization, IIO attributes, motion events, triggered buffering, triggers, and runtime/system power management.

## Important APIs/Data Structures
- `struct bmg160_data` stores regmap, IRQ, triggers, mutex, scale/bandwidth state, event state, orientation, and scan buffer.
- `bmg160_read_raw()` and `bmg160_write_raw()` expose raw gyro/temp values, scale, sample frequency, and LPF frequency.
- Event callbacks expose any-motion threshold and enable state.
- `bmg160_core_probe()` and `bmg160_core_remove()` are exported to bus wrappers.
- `bmg160_pm_ops` is exported for I2C/SPI drivers.

## Control Flow
Core probe enables regulators, reads the mount matrix, initializes the chip, sets up IIO channels, optionally requests IRQ and registers data-ready and motion triggers, configures a triggered buffer, enables runtime PM, and registers the IIO device. Raw reads power the chip as needed and reject direct angular reads while the buffer is active. Writes temporarily power up the device, program bandwidth/filter/range registers, then return it to autosuspend. IRQ handlers split data-ready trigger polling from motion-event reporting.

## Dependencies
The core depends on regmap, regulator bulk enable, IIO core, IIO buffer and triggered-buffer helpers, trigger APIs, runtime PM, and firmware mount-matrix parsing.

## Integration Points
`bmg160_i2c.c` and `bmg160_spi.c` provide the bus regmap and IRQ. Kconfig `BMG160` selects buffer/trigger support and hidden bus symbols. User space receives IIO angular velocity, temperature, mount matrix, sample-frequency/scale availability, any-motion events, and buffered scan data.

## Risks
The driver has several state flags for data-ready trigger, motion trigger, and event enablement; inconsistent transitions can leave interrupts enabled or power state mismatched. Direct reads must not race buffered capture. Motion-event threshold writes are blocked while events are enabled.

## Test/Build Signals
Build with `CONFIG_BMG160` plus I2C and/or SPI wrappers. Runtime signals include chip-ID validation, regulator enablement, mount-matrix read, working raw temp/axis reads, accepted sample-rate/scale/filter writes, IRQ-backed data-ready buffers, any-motion events, and autosuspend/resume transitions.
