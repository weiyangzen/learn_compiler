# Research: sources/linux/drivers/net/Makefile

## Purpose
This Makefile maps network-device Kconfig symbols to core network driver objects and family subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_...)` entries include virtual devices, tunnel devices, PHY/MDIO infrastructure, hardware families, and protocol-specific subtrees.
- `obj-y += phy/`, `pse-pd/`, `mdio/`, and `pcs/` force always-visited infrastructure directories.
- `obj-$(CONFIG_ARCNET) += arcnet/` links the ARCnet subtree into network-device builds.

## Control Flow
There is no runtime control flow. Kbuild traverses or compiles objects according to resolved config symbols, building modules or built-in objects as requested.

## Dependencies
The file depends on symbols declared in `drivers/net/Kconfig` and subordinate Kconfig files. Composite drivers such as VXLAN and ARCnet rely on their own subdirectory Makefiles.

## Integration Points
Top-level network driver selection flows from this file into specific drivers such as `amt.o`, `Space.o`, and `arcnet/`. It is the build bridge between Kconfig and the C files covered in this work item.

## Risks
Ordering matters for built-in objects and infrastructure directories. A symbol/object mismatch would produce missing driver builds or unresolved symbols, especially for shared helpers such as ARCnet core/protocol modules.

## Test/Build Signals
Build signals are Kbuild traversal and successful compilation under targeted configs, allmodconfig, and allyesconfig. `CONFIG_NETDEV_LEGACY_INIT` should include `Space.o`; `CONFIG_AMT` should include `amt.o`; `CONFIG_ARCNET` should descend into `arcnet/`.
