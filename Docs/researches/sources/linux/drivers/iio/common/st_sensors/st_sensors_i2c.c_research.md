# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_i2c.c

## Purpose
Provides the common I2C setup helper for ST IIO sensor drivers.

## Important APIs/Data Structures
- `st_sensors_i2c_configure()` initializes the regmap, stores the IIO device as client data, sets the IIO device name, and records the IRQ.
- Two `regmap_config` variants select plain 8-bit register access or access with the ST multi-read flag `0x80`.

## Control Flow
The configure helper chooses the regmap config based on `sdata->sensor_settings->multi_read_bit`, calls `devm_regmap_init_i2c()`, stores `indio_dev` with `i2c_set_clientdata()`, copies `client->name` into `indio_dev->name`, and stores `client->irq`.

## Dependencies
Depends on I2C, regmap I2C backend, IIO core, and ST common public structures from `linux/iio/common/st_sensors_i2c.h`.

## Integration Points
Concrete ST I2C sensor drivers call this after allocating their IIO device and assigning sensor settings. The resulting `sdata->regmap` is consumed by ST core, trigger, and buffer helpers.

## Risks
Incorrect `multi_read_bit` settings will make multi-byte reads use the wrong register address flag. The function assumes `sensor_settings` is already populated before configuration.

## Test/Build Signals
Build signal is export of `st_sensors_i2c_configure` in the `IIO_ST_SENSORS` namespace and Kconfig selection of `REGMAP_I2C`. Runtime signals are successful regmap initialization and correct IRQ/name propagation.
