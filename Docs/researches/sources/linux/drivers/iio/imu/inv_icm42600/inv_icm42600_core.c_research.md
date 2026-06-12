# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_core.c

## Purpose
This file implements the shared core for InvenSense ICM-426xx devices. It defines regmap configuration, chip identification/defaults, common sensor power/config helpers, WOM/APEX control, interrupt handling, FIFO/timestamp setup, regulator and runtime PM handling, and the exported probe entry for bus transports.

## Important APIs/Data Structures
- `inv_icm42600_regmap_config` and `inv_icm42600_spi_regmap_config` describe banked virtual register access, volatile ranges, FIFO no-increment reads, maple cache, and SPI single-write behavior.
- `struct inv_icm42600_hw` maps chip enum values to WHOAMI values, names, and default configuration.
- `inv_icm42600_default_conf` and `inv_icm42686_default_conf` define initial gyro/accel/temp configuration.
- `inv_icm42600_set_accel_conf()`, `inv_icm42600_set_gyro_conf()`, and `inv_icm42600_set_temp_conf()` update sensor registers and power modes.
- `inv_icm42600_enable_wom()` and `inv_icm42600_disable_wom()` control Wake-on-Motion hardware and interrupts.
- `inv_icm42600_core_probe()` is the exported common probe called by bus drivers.
- `inv_icm42600_pm_ops` exports system and runtime PM operations.

## Control Flow
Core probe validates chip enum, retrieves INT1 or fallback interrupt, reads IRQ trigger/open-drain properties, allocates shared state, reads mount matrix, enables regulators, waits for power-up, resets and validates the chip, runs bus-specific setup, configures endian/clock defaults, applies default sensor configuration, enables timestamp registers, initializes FIFO, creates gyro and accel IIO devices, requests a threaded IRQ, and enables runtime PM autosuspend.

The IRQ top half captures gyro and accel timestamps. The threaded handler reads APEX/WOM status when enabled, pushes accel events through the accel helper, reads primary interrupt status, warns on FIFO full, and reads/parses FIFO on threshold interrupts. PM suspend saves sensor state, stops FIFO, optionally keeps accel/WOM active for wakeup, powers down sensors and possibly VDDIO; resume restores regulators/IRQ/APEX/sensor state and FIFO streaming. Runtime suspend powers down sensors and VDDIO; runtime resume re-enables VDDIO.

## Dependencies
- Depends on regmap, regulator framework, device properties, IRQ helpers, runtime/system PM, mutexes, IIO core, and shared headers `inv_icm42600.h` and `inv_icm42600_buffer.h`.
- Calls accel, gyro, buffer, and timestamp helper functions.
- Bus transports supply a regmap, chip ID enum, and `inv_icm42600_bus_setup` callback.

## Integration Points
- I2C/SPI transport modules consume exported regmap configs, PM ops, and `inv_icm42600_core_probe()`.
- Accel and gyro IIO devices share the same `struct inv_icm42600_state`, lock, FIFO, timestamp snapshots, and power configuration.
- Device firmware supplies mount matrix, INT1 interrupt, and optional `drive-open-drain`.
- Runtime PM integrates with sensor direct reads, buffer lifecycle, and event enablement.

## Risks
- Sensor configuration helpers update shared gyro/accel filter registers, so lock discipline is critical.
- Startup/stop sleeps are required after power-mode changes; skipping them can produce unstable reads.
- Suspend wakeup behavior depends on APEX WOM state and accel device wakeup capability.
- Incorrect IRQ trigger/open-drain properties can make FIFO/event interrupts unreliable.
- Regulator state is coupled to runtime PM; unbalanced resume/suspend paths can leave VDDIO disabled or enabled unexpectedly.

## Test/Build Signals
- Build with ICM42600 core plus I2C/SPI wrappers and verify namespace exports.
- Runtime signals include WHOAMI match for each supported chip, successful reset-done status, regulator enable/disable sequencing, gyro and accel IIO device registration, FIFO threshold interrupts producing buffered samples, WOM wake events, and clean system/runtime suspend-resume.
