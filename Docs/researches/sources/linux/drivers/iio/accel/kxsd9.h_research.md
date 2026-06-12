# Research: sources/linux/drivers/iio/accel/kxsd9.h

## Purpose
This header defines the private interface between KXSD9 bus wrappers and the shared KXSD9 IIO core. It does not implement logic; it publishes common probe/remove and PM hooks.

## Important APIs/Data Structures
The header declares `kxsd9_common_probe(struct device *dev, struct regmap *map, const char *name)`, `kxsd9_common_remove(struct device *dev)`, and `extern const struct dev_pm_ops kxsd9_dev_pm_ops`. It also defines `KXSD9_STATE_RX_SIZE` and `KXSD9_STATE_TX_SIZE`, although the listed KXSD9 SPI/core files do not use those macros directly.

## Control Flow
Bus-specific code includes this header, creates a regmap, and calls `kxsd9_common_probe()`. During driver removal, the bus wrapper calls `kxsd9_common_remove()`. The wrapper also references `kxsd9_dev_pm_ops` in its driver structure so runtime PM callbacks are provided by the core.

## Dependencies
The declarations depend on Linux `struct device`, `struct regmap`, and `struct dev_pm_ops` types. The header includes `<linux/device.h>` and `<linux/kernel.h>`.

## Integration Points
The header is the compile-time contract between `kxsd9-spi.c` and `kxsd9.c`. It also documents the symbol surface exported by the core namespace `IIO_KXSD9`.

## Risks
There is no include of `<linux/regmap.h>` in this header, so users rely on compatible forward declarations or prior includes for `struct regmap`. The unused RX/TX size macros may be historical leftovers and should not be treated as an active buffer contract without checking call sites.

## Test/Build Signals
Successful build requires prototypes here to match the exported definitions in `kxsd9.c` and the calls in `kxsd9-spi.c`. The header has no runtime behavior or standalone tests.
