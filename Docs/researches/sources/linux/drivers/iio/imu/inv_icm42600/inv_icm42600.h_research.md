# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600.h

## Purpose
This header is the central shared contract for the InvenSense ICM-426xx IIO driver family. It defines supported chips, sensor modes, scale/ODR enums, driver state, register addresses and bitfields, timing constants, exported core APIs, and cross-file accel/gyro/FIFO interfaces.

## Important APIs/Data Structures
- `enum inv_icm42600_chip` identifies supported chip variants including ICM42600, ICM42602, ICM42605, ICM42686, ICM42622, ICM42688, and ICM42631.
- `enum inv_icm42600_sensor_mode`, gyro/accel full-scale enums, `enum inv_icm42600_odr`, and `enum inv_icm42600_filter` encode common configuration values.
- `struct inv_icm42600_sensor_conf`, `struct inv_icm42600_conf`, `struct inv_icm42600_suspended`, and `struct inv_icm42600_apex` hold desired/current sensor and event state.
- `struct inv_icm42600_state` is the shared device state with lock, chip identity, regmap, regulator, IRQ, mount matrix, sensor IIO devices, timestamp snapshots, APEX state, FIFO state, and DMA-aligned scratch buffer.
- `struct inv_icm42600_sensor_state` stores per-IIO-device scales, power mode, filter, and timestamp helper state.
- Register macros cover bank selection, FIFO, interrupts, power, gyro/accel config, timestamp, WOM/APEX, offsets, and timing requirements.
- Exported declarations include regmap configs, PM ops, core probe, mount matrix helper, ODR conversion, sensor config setters, WOM control, debugfs access, and accel/gyro FIFO parsers.

## Control Flow
There is no executable flow. The header defines the data and register contract used by core setup, bus wrappers, accelerometer and gyroscope IIO devices, temperature handling, FIFO buffering, IRQ handling, and PM paths.

## Dependencies
- Includes bitfield/regmap/mutex/regulator/PM/IIO headers, the InvenSense timestamp helper, and `inv_icm42600_buffer.h`.
- Depends on cross-file implementations in `inv_icm42600_core.c`, `inv_icm42600_accel.c`, `inv_icm42600_buffer.c`, and listed-but-not-in-this-work-item gyro/temp files.

## Integration Points
- Bus drivers call `inv_icm42600_core_probe()` with a chip ID and bus setup callback.
- Accel and gyro files use shared state and config helpers to coordinate power, FIFO, timestamps, and events.
- Buffer code uses the register macros and state fields to enable FIFO, read packets, and dispatch parsing to sensor files.

## Risks
- Register addresses are virtual banked addresses; wrong bank or address encoding can corrupt unrelated registers.
- Enum numeric values map directly to hardware bitfields and must remain synchronized with register macros.
- `struct inv_icm42600_state` is shared across multiple IIO devices, so callers must obey the locking expectations.
- Timing constants encode required power-up/start/stop delays and affect stability if changed.

## Test/Build Signals
- Build all shared objects and bus wrappers to validate declarations against implementations.
- Runtime validation comes from correct WHOAMI matching, register bank access, accel/gyro/temp IIO devices registering, FIFO timestamps working, and suspend/resume paths using the declared state consistently.
