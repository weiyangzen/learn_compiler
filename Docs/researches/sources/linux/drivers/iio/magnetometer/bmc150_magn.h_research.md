# Research: sources/linux/drivers/iio/magnetometer/bmc150_magn.h

## Purpose
This header declares the transport-neutral interface for the BMC150 magnetometer core. It lets I2C and SPI wrapper drivers share the same regmap configuration, PM operations, probe, and remove logic.

## Important APIs/Data Structures
The header declares `bmc150_magn_regmap_config`, `bmc150_magn_pm_ops`, `bmc150_magn_probe(struct device *dev, struct regmap *regmap, int irq, const char *name)`, and `bmc150_magn_remove(struct device *dev)`. No private structures are exposed; state remains encapsulated in `bmc150_magn.c`.

## Control Flow
There is no runtime control flow in the header. Transport drivers include it, initialize an I2C or SPI regmap, then call `bmc150_magn_probe()`. On remove, they call `bmc150_magn_remove()`.

## Dependencies
The declarations require kernel `struct device`, `struct regmap`, and `struct dev_pm_ops` types from included headers in users of this header. The implementation exports the corresponding symbols in namespace `IIO_BMC150_MAGN`, and wrappers import that namespace.

## Integration Points
This file is the ABI boundary between `bmc150_magn.c` and the bus-specific `bmc150_magn_i2c.c` and `bmc150_magn_spi.c` files. It also carries the include guard `_BMC150_MAGN_H_`.

## Risks
Any signature change must be coordinated across both wrappers and exported-symbol users. Because the header does not include all forward declarations itself, include ordering in wrappers must continue to provide complete type declarations.

## Test/Build Signals
Successful builds of both `CONFIG_BMC150_MAGN_I2C` and `CONFIG_BMC150_MAGN_SPI` verify that the declarations and exported symbols match. Namespace import warnings are a useful signal if the header/core/wrapper linkage drifts.
