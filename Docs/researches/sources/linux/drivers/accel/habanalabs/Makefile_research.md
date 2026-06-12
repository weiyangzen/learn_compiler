# Research: sources/linux/drivers/accel/habanalabs/Makefile

## Purpose
- Defines the top-level Kbuild composition of the HabanaLabs driver from common and ASIC-specific object lists.

## Important APIs/Data Structures
- Primary module target: `habanalabs.o`.
- Included object-list fragments: `common/Makefile`, `gaudi2/Makefile`, `gaudi/Makefile`, `goya/Makefile`.
- Conditional debugfs object: `common/debugfs.o` under `CONFIG_DEBUG_FS`.

## Control Flow
- When `CONFIG_DRM_ACCEL_HABANALABS` is enabled, Kbuild concatenates the common object list with the ASIC-family object lists and optional debugfs support into the final module.

## Dependencies
- Depends on the config symbol from the local Kconfig and on the subordinate Makefiles to define `HL_COMMON_FILES`, `HL_GAUDI2_FILES`, `HL_GAUDI_FILES`, and `HL_GOYA_FILES`.

## Integration Points
- This file is the aggregation point that turns the large multi-ASIC Habana driver tree into one kernel module.

## Risks
- Build-graph mistakes here can silently omit an ASIC family or common subsystem without touching source code.

## Test/Build Signals
- Build signals: the final module links all requested common and ASIC objects, plus debugfs when enabled.
- Runtime signals: none directly; this is build metadata.
