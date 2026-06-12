# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_acpi.c

## Purpose
This file handles ACPI-specific creation and deletion of secondary I2C clients behind the MPU auxiliary mux, with a DMI quirk path for known systems such as the Asus Transformer Book T100TA.

## Important APIs/data structures
- `inv_mpu_acpi_create_mux_client()` creates a client on the driver's mux adapter when ACPI describes a secondary device.
- `inv_mpu_acpi_delete_mux_client()` unregisters that client.
- `inv_mpu_dev_list[]` and `asus_t100_matched()` identify platform quirks.
- `asus_acpi_get_sensor_info()` parses the vendor `CNF0` ACPI object.
- `inv_mpu_process_acpi_config()` extracts primary and secondary I2C addresses from ACPI resources.

## Control flow
When ACPI is enabled, create first checks the ACPI companion and DMI table. For the Asus quirk it reads `CNF0` to fill board info. Otherwise it extracts two I2C addresses from ACPI resources and, if a secondary address exists, derives a `-client` device type and creates an I2C client on mux adapter 0. Without ACPI support, both exported functions are no-ops.

## Dependencies
It depends on ACPI, DMI, I2C, wordpart helpers, and `inv_mpu_iio.h` for state access. The non-ACPI fallback depends only on the public prototypes.

## Integration points
`inv_mpu_i2c.c` calls create after adding the mux adapter and calls delete during remove. The created client allows external auxiliary devices described by firmware to bind normally.

## Risks
Vendor ACPI package parsing assumes specific object shapes. The static `matched_product_name` can be affected by DMI checks across calls. If secondary address extraction fails, no client is created, which is valid but may hide incomplete firmware descriptions.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_ACPI`. Runtime signals include mux client creation on ACPI systems with secondary addresses, correct cleanup on remove, and no regression on systems without ACPI companions.
