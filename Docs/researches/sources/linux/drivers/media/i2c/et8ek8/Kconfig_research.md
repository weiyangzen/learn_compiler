# Research: sources/linux/drivers/media/i2c/et8ek8/Kconfig

## Purpose
This Kconfig fragment defines the `VIDEO_ET8EK8` build option for the Toshiba ET8EK8 5 MP camera sensor driver, noting its use in the Nokia N900/RX-51 platform.

## Important APIs/Data Structures
- `config VIDEO_ET8EK8` is a tristate symbol, allowing the driver to be built in, built as a module, or omitted.
- The prompt is `ET8EK8 camera sensor support`.
- The help text describes the hardware target and example platform.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting this symbol controls whether the ET8EK8 object declared in the local Makefile participates in the media I2C build.

## Dependencies
This fragment does not declare explicit `depends on` or `select` clauses. It relies on the surrounding media I2C Kconfig hierarchy to provide the relevant I2C, media, and V4L2 context.

## Integration Points
- The local Makefile consumes `CONFIG_VIDEO_ET8EK8` to build `et8ek8.o`.
- The driver implementation binds to `toshiba,et8ek8` OF nodes and the `et8ek8` I2C ID when this symbol is enabled.
- Distribution and board defconfigs use this symbol to include or exclude ET8EK8 support.

## Risks
- Because no explicit dependencies are listed here, dependency correctness depends on parent menus and broader media configuration.
- The short help text does not mention firmware requirements such as reset GPIO, `vana` regulator, and external clock, so integrators must inspect the driver or bindings.
- Renaming the symbol would break existing defconfigs and Makefile linkage.

## Test/Build Signals
- Menuconfig should expose the tristate entry under the media I2C sensor area.
- `CONFIG_VIDEO_ET8EK8=m` should produce the module object described by the local Makefile.
- Build failures in `et8ek8_driver.c` or `et8ek8_mode.o` are the practical signal that parent dependencies are incomplete.
