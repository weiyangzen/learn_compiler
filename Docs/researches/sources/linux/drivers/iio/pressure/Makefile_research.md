# Research: sources/linux/drivers/iio/pressure/Makefile

## Purpose
This Makefile maps IIO pressure sensor Kconfig symbols to object files and defines composite objects for drivers with shared cores. It is the build-system bridge between `Kconfig` selections and compiled pressure driver modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...o` entries include individual driver objects.
- `bmp280-objs := bmp280-core.o bmp280-regmap.o` combines BMP280 core logic and regmap policy into the `bmp280` module.
- `st_pressure-y` and `st_pressure-$(CONFIG_IIO_BUFFER)` show conditional composition for ST pressure support.

## Control Flow
There is no runtime control flow. Kbuild expands each `obj-*` assignment according to active configuration symbols, then links either built-in objects or loadable modules.

## Dependencies
- Depends on Kbuild and on symbol names declared in `sources/linux/drivers/iio/pressure/Kconfig`.
- Composite module definitions must match exported symbols and namespace imports in corresponding C files.

## Integration Points
- Works with bus/core split drivers such as ABP2030PA, BMP280, HSC030PA, MPRLS0025PA, and ZPA2326.
- Determines final module names such as `bmp280`, `bmp280-i2c`, `abp2030pa`, and `abp2030pa_i2c`.
- Kept alphabetically by source driver family, matching the local maintenance comment.

## Risks
- Adding a Kconfig symbol without a Makefile entry silently prevents compilation.
- Adding a Makefile object without the right Kconfig dependencies can expose missing include or link dependencies.
- Composite object ordering and names matter for exported symbol namespace expectations.

## Test/Build Signals
- Kernel build with selected pressure drivers should compile all selected object files.
- `modpost` errors for unresolved symbols or missing namespace imports identify Makefile/Kconfig/core split issues.
- Modular build output is the easiest validation for expected module names.
