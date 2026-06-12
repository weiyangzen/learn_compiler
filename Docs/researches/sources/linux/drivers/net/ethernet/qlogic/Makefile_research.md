# Research: sources/linux/drivers/net/ethernet/qlogic/Makefile

## Purpose
- Dispatches QLogic Ethernet driver builds from vendor-level Kconfig symbols to individual object files or subdirectories.
- Contains only Kbuild routing for QLogic Ethernet families.

## Important APIs/Data Structures
- `obj-$(CONFIG_QLA3XXX) += qla3xxx.o` builds the single-file QLA3XXX driver.
- `obj-$(CONFIG_QLCNIC) += qlcnic/` recurses into qlcnic.
- `obj-$(CONFIG_NETXEN_NIC) += netxen/` recurses into netxen.
- `obj-$(CONFIG_QED) += qed/` and `obj-$(CONFIG_QEDE)+= qede/` recurse into FastLinQ core and Ethernet drivers.

## Control Flow
- Kbuild evaluates each `obj-$(CONFIG_*)` line after Kconfig resolution.
- Enabled tristate symbols include built-in objects for `y` or module objects for `m`, with child Makefiles defining their internal object lists.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/net/ethernet/qlogic/Kconfig`.
- Depends on standard Kbuild recursion and on the named subdirectories/files existing.

## Integration Points
- Connects top-level Ethernet build traversal to QLogic driver implementations.
- Passes module/built-in selection down to `netxen/Makefile`, `qlcnic/Makefile`, `qed/Makefile`, and `qede/Makefile`.

## Risks
- A typo in a config symbol or directory name prevents the driver from being built even when Kconfig is enabled.
- The `CONFIG_QEDE` line lacks a space before `+=`; Kbuild accepts this style, but it is visually easier to miss in reviews.
- Link failures for child drivers require investigation in the child Makefiles and source, not here.

## Test/Build Signals
- Build signal is that each enabled QLogic driver contributes its expected object or subdirectory.
- A targeted build with `CONFIG_NETXEN_NIC=m` should enter `netxen/` and produce `netxen_nic.ko`.
- There are no runtime signals in this file.
