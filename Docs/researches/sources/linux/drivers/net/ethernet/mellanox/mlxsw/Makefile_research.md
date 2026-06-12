# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/Makefile

## Purpose
`mlxsw/Makefile` maps mlxsw Kconfig symbols to kbuild objects for the Mellanox switch core, PCI and I2C transports, Spectrum ASIC driver, optional DCB/PTP/hwmon/thermal components, and minimal driver.

## Important APIs And Data Structures
- `obj-$(CONFIG_MLXSW_CORE) += mlxsw_core.o` and `mlxsw_core-objs` list core components.
- Optional core additions are gated by `CONFIG_MLXSW_CORE_HWMON` and `CONFIG_MLXSW_CORE_THERMAL`.
- `obj-$(CONFIG_MLXSW_PCI)` and `obj-$(CONFIG_MLXSW_I2C)` build transport modules.
- `obj-$(CONFIG_MLXSW_SPECTRUM)` and `mlxsw_spectrum-objs` list the large Spectrum driver object set.
- Conditional additions include Spectrum DCB and PTP support; `CONFIG_MLXSW_MINIMAL` builds the minimal object.

## Control Flow
Kbuild compiles and links object lists according to enabled config symbols. Composite objects gather many source files into `mlxsw_core.o`, `mlxsw_spectrum.o`, transport objects, or the minimal driver.

## Dependencies
- Kconfig symbols from `mlxsw/Kconfig` and other kernel config symbols such as PTP.
- The source files listed in each composite object.
- Parent Makefile traversal into the mlxsw directory.

## Integration Points
- Ensures command, register, resource, trap, spectrum, and transport code link into the selected driver modules.
- Optional feature objects extend the same composite modules rather than becoming standalone drivers.
- `cmd.h` is header-only but used by many compiled objects selected here.

## Risks
- Large object lists are easy to desynchronize when files are renamed, added, or made conditional.
- Optional objects must match preprocessor expectations in shared headers and source files.
- Missing transport/core linkage can produce unresolved symbols or runtime features silently absent from a module.

## Test/Build Signals
- Build tests should exercise the same config combinations as `Kconfig`.
- Link errors identify stale object names or missing conditional dependencies.
- Module contents can be checked to ensure optional hwmon/thermal/DCB/PTP code appears only when configured.
