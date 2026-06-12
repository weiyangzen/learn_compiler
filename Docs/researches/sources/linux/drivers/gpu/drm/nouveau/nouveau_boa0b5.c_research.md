# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_boa0b5.c

## Purpose
Implements Kepler-and-newer `NVA0B5` DMA copy BO migration with named launch flags for virtual pitch-to-pitch transfers.

## Important APIs/Data Structures
Exports `nve0_bo_move_copy` and `nve0_bo_move_init`. It uses `struct nouveau_mem` VMA slots, TTM resources, `struct nvif_push`, and `cla0b5.h` method definitions.

## Control Flow
The copy path waits for push space, programs source and destination upper/lower virtual addresses, page pitch, page line length, and total page count, then launches a non-pipelined, flush-enabled, multi-line DMA using virtual source and destination types. Initialization writes the low object handle through raw method `0x0000`.

## Dependencies
Depends on Nouveau BO/DMA/memory headers, `nvif/push906f.h`, and `NVA0B5` class definitions.

## Integration Points
`nouveau_bo_move_init` prefers this implementation for many modern `COPY` and `GRCE` class entries from `0xa0b5` through newer class IDs. `nouveau_dmem.c` also uses the same `NVA0B5` class family for system/VRAM migration helpers.

## Risks
One launch covers `PFN_UP(new_reg->size)` pages; very large resources depend on hardware line-count capacity for the selected class. Flush and fence behavior must align with the caller's `ttm_bo_move_accel_cleanup` path.

## Test/Build Signals
Expected runtime logs include `MM: using COPY`, `GRCE`, or a newer copy engine name. Test VRAM pressure, PRIME copies, suspend/resume eviction, and dmem migration on Pascal+ where this class family is central.
