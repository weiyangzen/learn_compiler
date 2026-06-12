# Research: sources/linux/drivers/net/ethernet/chelsio/Makefile

## Purpose
This Makefile is the top-level build dispatcher for Chelsio Ethernet drivers. It maps Kconfig symbols to the Chelsio driver subdirectories that should participate in the kernel build.

## Important APIs/Data Structures
- `obj-$(CONFIG_CHELSIO_T1) += cxgb/` builds the T1 driver directory.
- `obj-$(CONFIG_CHELSIO_T3) += cxgb3/` builds the T3 driver directory.
- `obj-$(CONFIG_CHELSIO_T4) += cxgb4/` builds the T4/T5/T6 physical-function driver directory.
- `obj-$(CONFIG_CHELSIO_T4VF) += cxgb4vf/` builds the SR-IOV VF driver directory.
- `obj-$(CONFIG_CHELSIO_LIB) += libcxgb/` builds the shared Chelsio library.
- `obj-$(CONFIG_CHELSIO_INLINE_CRYPTO) += inline_crypto/` builds Chelsio inline crypto support.

## Control Flow
There is no runtime logic. During kbuild evaluation, each selected `CONFIG_` symbol expands into a built-in or modular subdirectory entry, and kbuild descends into those directories to build the corresponding objects.

## Dependencies
- The symbols are defined by `sources/linux/drivers/net/ethernet/chelsio/Kconfig` and by the inline crypto Kconfig included from that file.
- Each referenced subdirectory must provide its own Makefile and source files.

## Integration Points
- This file connects Chelsio Kconfig choices to actual compilation.
- The `cxgb/Makefile` under this directory handles the detailed object list for `CONFIG_CHELSIO_T1`.
- Later-generation driver directories and `libcxgb` are selected through sibling Makefiles outside this work item.

## Risks
- Removing or renaming a subdirectory entry breaks builds for the corresponding Kconfig symbol.
- Shared-library selection is independent of physical driver selection here; Kconfig must ensure `CONFIG_CHELSIO_LIB` is enabled when users need `libcxgb`.
- Module/built-in propagation is controlled by the exact `obj-$()` form, so replacing it with unconditional entries would build unwanted drivers.

## Test/Build Signals
- Build validation should confirm that enabling each Chelsio symbol causes kbuild to enter only the expected subdirectory and that module versus built-in selection follows the Kconfig tristate value.
