# Research: sources/linux/drivers/hwmon/htu31.c

## Purpose

This I2C hwmon driver supports Measurement Specialties HTU31 temperature and humidity sensors. It exposes temperature, humidity, a writable heater-enable sysfs attribute, and a debugfs serial-number file.

## Important APIs/Data Structures

- `struct htu31_data` stores the I2C client, mutex, conversion wait time, latest temperature and humidity, serial number bytes, and heater state.
- CRC support uses a generated CRC8 table with polynomial `0x31`.
- `htu31_data_fetch_command()` sends the conversion command, waits, reads temperature/humidity bytes with CRCs, validates both CRCs, and converts values.
- `htu31_chip_info` exposes generated `temp1_input` and `humidity1_input` attributes; `htu31_groups` adds `heater_enable`.

## Control Flow

- `htu31_probe()` allocates state, sets conversion wait time, initializes a devm mutex, populates the CRC table, reads and validates the serial number, creates debugfs `serial_number`, and registers hwmon.
- Each hwmon read performs a fresh conversion under the mutex and returns temperature or humidity depending on type and attribute.
- `heater_enable_store()` parses a boolean, sends the heater on/off command under the same mutex, and updates cached heater state.
- Serial-number debugfs prints the three raw serial bytes.

## Dependencies

- I2C transfer and master-send APIs.
- CRC8 helpers, debugfs, hwmon generated attributes, hwmon sysfs helper macros, `guard(mutex)`, and sleep helpers.
- OF match support for `meas,htu31` when OF is enabled.

## Integration Points

- I2C ID is `htu31`; OF compatible is `meas,htu31`.
- Exposes read-only `temp1_input` and `humidity1_input`, plus `heater_enable` in the hwmon device group.
- Uses `client->debugfs` for the `serial_number` file.

## Risks

- Probe fails if serial-number read or CRC validation fails, so debugfs and hwmon never appear on marginal buses.
- Every hwmon read triggers a conversion; there is no cache window.
- Heater state is only the driver's cached state after successful writes, not a readback from hardware.
- `htu31_read_serial_number()` checks only negative transfer errors, not short positive transfer counts in this snapshot.

## Test/Build Signals

- Build should resolve CRC8 table declaration/population, debugfs, I2C, and hwmon APIs.
- Probe tests should include valid serial CRC, bad serial CRC, and I2C transfer failure.
- Runtime tests should validate temperature and humidity CRC mismatch handling, conversion formulas, and read serialization through the mutex.
- Sysfs tests should verify boolean parsing and heater command selection for on/off writes.
