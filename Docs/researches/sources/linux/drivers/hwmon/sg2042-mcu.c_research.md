# Research: sources/linux/drivers/hwmon/sg2042-mcu.c

## Purpose
This I2C driver exposes Sophgo SG2042 power-control MCU telemetry and controls. It reports SoC and board temperatures through hwmon, provides writable critical/repower thresholds, exposes reset and repower-policy sysfs attributes, and adds debugfs identification registers.

## Important APIs/Data Structures
- `struct sg2042_mcu_data` stores the I2C client and mutex for threshold updates.
- Register constants define fixed MCU byte registers for temperatures, thresholds, uptime, reset reason, policy, and debug identity fields.
- `sg2042_mcu_info` declares two temp channels; channel 0 has writable critical and hysteresis thresholds.
- `DEFINE_MCU_DEBUG_ATTR` creates simple debugfs readers for MCU metadata.

## Control Flow
Probe checks SMBus byte/block support, allocates state, registers a hwmon device with extra driver sysfs groups, and creates debugfs files. Hwmon reads select the temperature or threshold register and return millidegrees. Writes clamp to 0..255 C, lock the mutex, read the complementary threshold, enforce `crit >= hyst`, and write the selected register. Additional sysfs attributes expose reset count, uptime, reset reason, and repower policy string mapping.

## Dependencies
The driver depends on I2C SMBus byte and block functions, hwmon, debugfs, driver `dev_groups`, mutex guard cleanup syntax, and OF/I2C matching.

## Integration Points
The I2C driver binds to `sophgo,sg2042-hwmon-mcu` and device ID `sg2042-hwmon-mcu`. Hwmon exposes standard temp attributes, while driver-level sysfs groups and debugfs expose MCU-specific diagnostics.

## Risks
Threshold values have only byte precision in Celsius. The invariant check rejects `crit < hyst` but allows equality. Uptime is read as two bytes without checking that the block read returned the exact requested length. `devm_kmalloc()` leaves padding/uninitialized fields, though both struct members are set before use.

## Test/Build Signals
Build should include debugfs and I2C. Runtime tests should cover threshold writes in both orders, invalid repower policy strings, register read/write failures, sysfs group presence, debugfs reads, and block uptime short-transfer behavior.
