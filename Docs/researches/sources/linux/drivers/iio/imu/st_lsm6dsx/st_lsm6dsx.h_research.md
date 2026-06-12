# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx.h

## Purpose

This header is the shared contract for the ST LSM6DSx core, FIFO, sensor-hub, and bus transport files. It defines supported hardware IDs, channel macros, per-chip settings structures, runtime state structures, and exported helper prototypes.

## Important APIs/Data Structures

- Device-name macros and `enum st_lsm6dsx_hw_id` enumerate supported IMU variants.
- Channel macros `ST_LSM6DSX_CHANNEL_ACC()` and `ST_LSM6DSX_CHANNEL()` define common IIO channel templates with mount-matrix extension info.
- `struct st_lsm6dsx_settings` describes per-chip registers, IDs, channels, ODR/full-scale tables, FIFO ops, timestamp settings, sensor-hub settings, and event settings.
- `struct st_lsm6dsx_sensor` stores per-IIO-device state such as ODR, gain, watermark, decimator, timestamp reference, and external sensor info.
- `struct st_lsm6dsx_hw` stores shared hardware state, locks, masks, IRQ routing, FIFO buffer, settings, orientation, and per-sensor scan buffers.
- Inline locked regmap helpers serialize accesses with `page_lock`.
- Exported prototypes cover probe, enable, FIFO, sensor-hub, ODR, watermark, and page-switch operations.

## Control Flow

- Bus drivers include this header to call `st_lsm6dsx_probe()` and use PM ops.
- Core code allocates `st_lsm6dsx_hw` and one `st_lsm6dsx_sensor` per IIO device according to the selected settings table entry.
- FIFO and sensor-hub files use the shared state masks, decimators, and helper prototypes to coordinate with the core.
- `st_lsm6dsx_device_set_enable()` dispatches internal sensors to core enable logic and external sensor-hub devices to shub enable logic.

## Dependencies

- IIO core types and mount-matrix extension support.
- Regulator consumer declarations for power setup in the core.
- Regmap users rely on the locked helper wrappers defined here.
- Platform/firmware data is referenced by implementation files through the shared settings model.

## Integration Points

- The header ties together `st_lsm6dsx_core.c`, `st_lsm6dsx_buffer.c`, `st_lsm6dsx_shub.c`, and all bus wrappers.
- `st_lsm6dsx_available_scan_masks` is reused for internal and external three-axis devices.
- `st_lsm6dsx_ext_info` exposes mount-matrix data on channels through the IIO ABI.

## Risks

- The settings structures are broad and sparse; missing register addresses or masks change feature availability at runtime.
- Scan masks assume three-axis data plus timestamp; extending channel layouts requires careful buffer/FIFO updates.
- Locking depends on callers using the provided locked helpers when register pages may change.
- External sensor IDs share the same enable and FIFO masks as internal devices, so enum ordering is part of the ABI between files.

## Test/Build Signals

- Build signal: all LSM6DSX compilation units include this header without duplicate definitions.
- ABI signal: mount matrix extension info should appear on internal and sensor-hub channels.
- Link signal: prototypes must match exported definitions in core, buffer, and shub objects.
- Runtime signal: `st_lsm6dsx_device_set_enable()` should select the right enable path for internal versus external sensors.
