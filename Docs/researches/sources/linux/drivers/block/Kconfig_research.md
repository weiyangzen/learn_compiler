# Research: sources/linux/drivers/block/Kconfig

## Purpose
This Kconfig file defines the configuration surface for Linux block-device drivers under `drivers/block`. Within the requested subset, its most relevant role is exposing `CONFIG_AMIGA_FLOPPY` and `CONFIG_ATA_OVER_ETH`, plus the surrounding menu structure and dependencies that control whether `amiflop.c` and the AoE driver are built.

## Important APIs/Data Structures
- `menuconfig BLK_DEV`: top-level menu guarding block-device drivers.
- `config AMIGA_FLOPPY`: tristate gated by `AMIGA`.
- `config ATA_OVER_ETH`: tristate gated by `NET`.
- Companion build options around the same directory, including other block drivers, `BLK_DEV_*` options, and external `source` inclusions.
- There are no runtime data structures; this is build-time configuration metadata.

## Control Flow
- If `BLK_DEV` is disabled, the entire submenu is skipped.
- If `BLK_DEV` is enabled, Kconfig exposes many block driver toggles. For this subset:
  - `AMIGA_FLOPPY` becomes selectable only on Amiga platforms.
  - `ATA_OVER_ETH` becomes selectable only when networking support is present.
- The resulting config symbols feed `drivers/block/Makefile` and `drivers/block/aoe/Makefile`, which decide whether `amiflop.o` and `aoe.o` are compiled and linked.

## Dependencies
- Kconfig language and the broader kernel config system.
- Architecture symbols such as `AMIGA`, `NET`, and `BLOCK`.
- Included Kconfig fragments from sibling block-driver directories.

## Integration Points
- `drivers/block/Makefile` uses `CONFIG_AMIGA_FLOPPY`.
- `drivers/block/aoe/Makefile` uses `CONFIG_ATA_OVER_ETH`.
- Kernel builders interact with this file through `menuconfig`, `xconfig`, defconfigs, or direct `.config` editing.

## Risks
- `ATA_OVER_ETH` has minimal dependency gating beyond `NET`, so selecting it without understanding its network-facing behavior may enable an uncommon storage stack.
- `AMIGA_FLOPPY` is platform-specific; enabling it on the wrong target is naturally prevented by the `AMIGA` dependency.
- Because this file is broad and shared, changes here can inadvertently reshape unrelated block-driver menus or build coverage.

## Test/Build Signals
- Main signal is the presence of `CONFIG_AMIGA_FLOPPY` and/or `CONFIG_ATA_OVER_ETH` in `.config`.
- Successful integration is visible when `make oldconfig/menuconfig` exposes these options and the corresponding objects appear in the block-driver build.
