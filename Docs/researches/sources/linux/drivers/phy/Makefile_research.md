# Research: sources/linux/drivers/phy/Makefile

## Purpose

This Makefile maps top-level PHY Kconfig symbols to built objects and descends into vendor PHY subdirectories when the generic PHY framework is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_GENERIC_PHY) += phy-core.o` builds the generic PHY core.
- `obj-$(CONFIG_GENERIC_PHY_MIPI_DPHY) += phy-core-mipi-dphy.o` builds MIPI D-PHY helpers.
- Driver-specific `obj-$(CONFIG_...) += ...o` lines connect Kconfig symbols to object files.
- The large `obj-$(CONFIG_GENERIC_PHY) += allwinner/ amlogic/ ...` block controls vendor subdirectory traversal.

## Control Flow

- Core/helper objects are listed first.
- Root-level driver object mappings follow.
- If `CONFIG_GENERIC_PHY` is enabled, kbuild recurses into all listed vendor subdirectories, where each vendor Makefile decides which objects to compile.

## Dependencies

- Kbuild, Kconfig symbols from `drivers/phy/Kconfig`, and vendor Makefiles.
- Source files named by root-level object mappings must exist in `drivers/phy/`.

## Integration Points

- This file is the build counterpart to `drivers/phy/Kconfig`.
- Vendor directories such as `allwinner/` and `amlogic/` are included only through this top-level traversal.
- Core PHY objects are prerequisites for almost all provider drivers selected by vendor Kconfigs.

## Risks

- Adding a Kconfig symbol without a matching object line makes the option build nothing.
- Adding a vendor Kconfig source without a matching directory in this Makefile prevents selected drivers from compiling.
- Tying vendor traversal to `CONFIG_GENERIC_PHY` assumes all vendor PHY drivers depend on or select the generic framework.

## Test/Build Signals

- `make drivers/phy/` should build selected root and vendor PHY objects.
- Randconfig should catch stale object names or missing vendor directories.
- Enabling a vendor driver such as `PHY_SUN4I_USB` should result in kbuild descending into `drivers/phy/allwinner/`.
