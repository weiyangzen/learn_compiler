# Research: sources/linux/drivers/block/drbd/Makefile

## Purpose
This `Makefile` defines the DRBD driver’s object composition for the kernel build. It maps the `CONFIG_BLK_DEV_DRBD` and `CONFIG_DEBUG_FS` symbols to the set of object files that become `drbd.o`.

## Important APIs/data structures
- `drbd-y` is the aggregate object list used by kbuild to link the DRBD core.
- `drbd-$(CONFIG_DEBUG_FS)` conditionally appends `drbd_debugfs.o`.
- `obj-$(CONFIG_BLK_DEV_DRBD) += drbd.o` is the top-level export that tells kbuild when to build the driver.

## Control flow
- When `CONFIG_BLK_DEV_DRBD` is enabled, kbuild links `drbd.o` from the objects enumerated in `drbd-y`.
- The object order groups metadata/build tagging (`drbd_buildtag.o`, `drbd_bitmap.o`, `drbd_proc.o`) before worker, receiver, request, activity-log, main, string, netlink, interval, and state logic.
- If `CONFIG_DEBUG_FS` is enabled, `drbd_debugfs.o` is added to the same composite object; otherwise the header-only stubs in `drbd_debugfs.h` remain the integration surface.

## Dependencies
- Depends indirectly on the Kconfig symbols `CONFIG_BLK_DEV_DRBD` and `CONFIG_DEBUG_FS`.
- Encodes source-level dependencies among the listed `.c` files by making them part of one linked unit.

## Integration points
- Integrates kbuild configuration with the DRBD runtime feature split: base driver always includes bitmap/activity-log/state machinery, while debugfs is optional.
- Mirrors the architectural split of the DRBD subsystem, making this file a compact map of major implementation modules.

## Risks
- Omitting a required object here would produce link-time failures or silently drop functionality.
- The conditional `drbd_debugfs.o` entry must stay aligned with the stubbed prototypes in `drbd_debugfs.h`; mismatches would surface as unresolved references or dead code paths.
- Object ordering is usually tolerant in modern kbuild, but surprising inter-object init assumptions should still be avoided.

## Test/build signals
- The strongest build signal is `obj-$(CONFIG_BLK_DEV_DRBD) += drbd.o`, which directly ties successful compilation to the main Kconfig symbol.
- `drbd-$(CONFIG_DEBUG_FS)` is the build-time signal for optional observability support.
- The short file is purely build metadata; there are no runtime tests or self-checks inside it.
