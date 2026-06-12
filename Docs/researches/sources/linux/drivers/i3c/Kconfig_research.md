# Research: sources/linux/drivers/i3c/Kconfig

## Purpose
This Kconfig file defines the top-level I3C subsystem option and the dependency helper used by drivers that can bind through either I3C or I2C.

## Important APIs/Data Structures
- `menuconfig I3C` is a tristate option that selects `I2C` and enables the I3C core.
- `source "drivers/i3c/master/Kconfig"` includes master controller driver options when I3C is enabled.
- `config I3C_OR_I2C` is a tristate helper for dual I3C/I2C client drivers.

## Control Flow
There is no runtime control flow. At configuration time, enabling `I3C` exposes master-controller choices and builds the core as built-in or module. `I3C_OR_I2C` defaults to `m` when I3C is modular and otherwise follows I2C, preventing built-in dual-protocol drivers from depending on a modular I3C core.

## Dependencies
- Selects `I2C`.
- Delegates controller-specific dependencies to `drivers/i3c/master/Kconfig`.

## Integration Points
- Controls whether `drivers/i3c/Makefile` builds `i3c.o` and the `master/` subdirectory.
- Documents that the I3C core module name is `i3c`.
- `I3C_OR_I2C` is intended for Kconfig `depends on` lines in device drivers using `module_i3c_i2c_driver()`.

## Risks
- Dual-protocol clients can be misconfigured if they depend directly on `I3C` or `I2C` instead of `I3C_OR_I2C`.
- Because I3C selects I2C, build issues in I2C compatibility paths can surface when enabling the I3C subsystem.

## Test/Build Signals
- Validate `CONFIG_I3C=y` and `CONFIG_I3C=m` builds.
- Check that master driver options are visible only under enabled I3C.
- Build at least one dual I3C/I2C client configuration using `I3C_OR_I2C`.
