# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600.h

## Purpose
This header is the central contract for the ICM-456xx driver. It defines chip state, sensor configuration, supported full-scale and ODR enums, register addresses and bit fields, temperature channel shape, exported core/sensor entry points, and PM ops.

## Important APIs/data structures
- `struct inv_icm45600_state` holds regmap, regulators, orientation, active configs, IIO devices, timestamps, FIFO state, and DMA-safe buffers.
- `struct inv_icm45600_chip_info` describes WHOAMI, name, defaults, and scale tables per chip.
- `struct inv_icm45600_sensor_conf` and `struct inv_icm45600_conf` cache mode, full-scale, ODR, and filter settings.
- Register macros cover direct and indirect registers, FIFO, interrupts, power management, offsets, filters, and WHOAMI values.
- Prototypes expose `inv_icm45600_core_probe()`, sensor init/parse functions, temp reads, config setters, and debugfs access.

## Control flow
The header has no executable flow. It defines the data and function contracts used by bus modules, core setup, accel/gyro devices, buffer management, and PM code.

## Dependencies
It includes kernel bit, limit, mutex, regmap, regulator, size, type, and IIO timestamp/header APIs, plus `inv_icm45600_buffer.h`. Its definitions are tightly coupled to the device register map and IIO channel semantics.

## Integration points
All ICM45600 source files include this header. Transport modules consume chip-info exports and core probe; core code fills `struct inv_icm45600_state`; sensor files use register and enum definitions; buffer code shares FIFO state and sensor bit masks.

## Risks
Register constants and enum values are hardware-facing; drift from datasheet encodings will misconfigure sensors. The header includes the buffer header while the buffer header forward-declares state, so structural changes need care to avoid cycles. Endianness in `INV_ICM45600_TEMP_CHAN` must match FIFO/direct data handling.

## Test/build signals
Compile coverage from every ICM45600 object is the first signal. Runtime validation includes correct WHOAMI matching, sane scale/ODR attributes, functional direct and buffered reads, and PM suspend/resume preserving state described by these structures.
