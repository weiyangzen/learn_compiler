# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/Makefile

## Purpose
This Makefile defines the object composition of the Chelsio T1 `cxgb` driver. It builds the `cxgb.o` module or built-in object when `CONFIG_CHELSIO_T1` is enabled and conditionally adds gigabit-specific PHY/switch objects when `CONFIG_CHELSIO_T1_1G` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_CHELSIO_T1) += cxgb.o` selects the composite driver object.
- `cxgb-$(CONFIG_CHELSIO_T1_1G) += mv88e1xxx.o vsc7326.o` conditionally adds gigabit support objects.
- `cxgb-objs` defines the core object list: `cxgb2.o`, `espi.o`, `tp.o`, `pm3393.o`, `sge.o`, `subr.o`, `mv88x201x.o`, `my3126.o`, plus any conditional `cxgb-y` objects.

## Control Flow
There is no runtime control flow. Kbuild uses the composite object list to link all selected T1 driver compilation units into `cxgb.o`.

## Dependencies
- `CONFIG_CHELSIO_T1` and `CONFIG_CHELSIO_T1_1G` are defined in the Chelsio Kconfig file.
- The listed source files must exist in the same `cxgb` directory and share internal headers such as `common.h`, `cphy.h`, and `cpl5_cmd.h`.

## Integration Points
- The top-level Chelsio Makefile recurses into this directory when `CONFIG_CHELSIO_T1` is selected.
- Conditional gigabit support is controlled by `CHELSIO_T1_1G`, matching the Kconfig prompt that says users with only 10G cards can disable it.
- The composite object name `cxgb.o` matches the module name documented by Kconfig.

## Risks
- Object ordering can matter for init sections or symbol resolution in old drivers; changes should be tested with both built-in and module builds.
- Disabling `CHELSIO_T1_1G` excludes `mv88e1xxx.o` and `vsc7326.o`, so boards requiring those components will not be supported.
- Missing object files or renamed sources cause immediate kbuild failures.

## Test/Build Signals
- Build `CONFIG_CHELSIO_T1=m` and built-in variants to ensure `cxgb.o` links.
- Build with `CHELSIO_T1_1G=y` and disabled to verify the conditional objects are included or omitted as expected.
