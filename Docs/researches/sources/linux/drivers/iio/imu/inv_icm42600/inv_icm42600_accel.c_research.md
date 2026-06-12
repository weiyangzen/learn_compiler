# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_accel.c

## Purpose
This file implements the accelerometer IIO device for the InvenSense ICM-426xx family. It provides direct accel reads, scale/ODR/calibration-bias controls, FIFO scan setup and parsing, mount matrix ext-info, power-mode selection, and Wake-on-Motion events.

## Important APIs/Data Structures
- `inv_icm42600_accel_channels[]` exposes X/Y/Z acceleration, temperature, timestamp, and a synthetic X-or-Y-or-Z WOM event channel.
- `struct inv_icm42600_accel_buffer` defines the buffered accel sample layout: accel data, temperature, and timestamp.
- `inv_icm42600_accel_ext_infos[]` provides mount matrix and `power_mode` enum controls.
- Scale tables differ for ICM42686 versus other chips; ODR conversion tables map IIO values to hardware ODR enums.
- `inv_icm42600_accel_info` wires IIO callbacks for raw access, availability, writes, scan mode, hardware FIFO, events, and debugfs register access.
- Exported functions are `inv_icm42600_accel_init()`, `inv_icm42600_accel_parse_fifo()`, and `inv_icm42600_accel_handle_events()`.

## Control Flow
Initialization allocates a per-accel IIO device, chooses the scale table for the chip, sets default low-power mode and averaging filter, initializes timestamp state, installs a kfifo buffer with shared buffer ops, registers the device, and enables wakeup support for accel events.

Direct raw reads claim direct mode, runtime-resume the parent, enable the accel sensor if needed, read a big-endian axis register, reject invalid sentinel data, and autosuspend. Scale and ODR writes update shared chip configuration under the parent lock; ODR writes also update timestamp period, FIFO period/watermark, and WOM threshold conversion. Calibration-bias access converts between IIO m/s^2 values and 12-bit hardware offset registers with shared-register preservation.

Buffered mode enables temp and/or accel FIFO bits in `update_scan_mode()`. FIFO parsing decodes packets from the shared FIFO buffer, skips invalid/missing accel samples, applies ODR changes to the timestamp helper, converts FIFO temperature to high-resolution format, and pushes samples to userspace. WOM controls convert IIO rate-of-change thresholds to hardware threshold bytes, enable/disable APEX WOM hardware, and push IIO ROC rising events from IRQ status.

## Dependencies
- Depends on shared state, register macros, and helpers from `inv_icm42600.h`.
- Uses FIFO packet helpers and setup ops from `inv_icm42600_buffer.h`.
- Uses temperature helpers from `inv_icm42600_temp.h`.
- Uses runtime PM, regmap, mutexes, math64/minmax/units, IIO kfifo buffers, IIO events, and InvenSense timestamp helpers.

## Integration Points
- `inv_icm42600_core_probe()` calls `inv_icm42600_accel_init()` and stores the resulting IIO device.
- IRQ handling in the core calls `inv_icm42600_accel_handle_events()` for WOM/APEX status.
- Shared buffer code calls `inv_icm42600_accel_parse_fifo()` after reading FIFO data.
- Gyro and accel share FIFO enable bits, watermark calculations, temperature enable, and chip power state.

## Risks
- Power mode cannot be changed while the accel sensor is on and is constrained by the selected ODR.
- WOM threshold is ODR-dependent; ODR changes must recompute the hardware threshold to preserve IIO semantics.
- Offset register fields are packed across shared registers, so writes must preserve neighboring axis bits.
- FIFO parsing assumes packet decode and timestamp counts stay synchronized with shared buffer state.
- Runtime PM calls use the parent regmap device and must balance autosuspend paths on failures.

## Test/Build Signals
- Build the shared ICM42600 module with accel, buffer, temp, and core objects linked.
- Runtime signals include accel IIO device registration, direct raw reads, scale/ODR/calibbias availability and writes, buffer enable with accel+temp scan mask, FIFO samples with timestamps, WOM event enable/value controls, and ROC rising events on interrupt.
