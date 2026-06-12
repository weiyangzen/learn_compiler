# Research: sources/linux/drivers/net/ethernet/apm/Makefile

## Purpose
- This vendor Makefile dispatches APM Ethernet builds into the original X-Gene and X-Gene v2 subdirectories.
- It contains no object list of its own beyond conditional subdirectory inclusion.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_XGENE) += xgene/` enables the original X-Gene driver directory.
- `obj-$(CONFIG_NET_XGENE_V2) += xgene-v2/` enables the v2 linked-list DMA driver directory.

## Control Flow
- Kbuild evaluates the two config-dependent lines after Kconfig has resolved `NET_XGENE` and `NET_XGENE_V2`.
- Selected subdirectories then provide their own module object composition.

## Dependencies
- Depends on the config symbols defined by the child Kconfig files and on the existence of `xgene/` and `xgene-v2/` subdirectories.
- Relies on standard kernel Kbuild semantics for directory recursion.

## Integration Points
- Bridges the vendor-level Ethernet directory with each concrete driver Makefile.
- Allows the two APM drivers to be built independently as built-in objects or modules according to their tristate symbols.

## Risks
- A config-symbol typo would silently prevent a selected driver from being built.
- Directory-level dispatch hides object composition here, so troubleshooting link errors requires checking the child Makefiles.

## Test/Build Signals
- Build signals are the appearance of `xgene/` objects when `CONFIG_NET_XGENE` is enabled and `xgene-v2/` objects when `CONFIG_NET_XGENE_V2` is enabled.
- There are no runtime tests in this file; it is validated by Kbuild traversal.
