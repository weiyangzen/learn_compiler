# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo85b5.c

## Purpose
Implements NVA3-era DMA copy class `NV85B5` for BO moves.

## Important APIs/Data Structures
Exports `nva3_bo_move_copy`. It uses `struct nouveau_mem` VMA addresses, TTM resources, `struct nvif_push`, and raw `NV85B5` method writes.

## Control Flow
The routine computes source/destination virtual offsets and a page count from the new resource size. It copies in chunks capped at 8191 lines, programming source and destination upper/lower addresses, page pitches, line length/count, then launching via method `0x0300` with value `0x00000110`.

## Dependencies
Depends on Nouveau BO/DMA/memory headers and `nvif/push206e.h`.

## Integration Points
Selected by `nouveau_bo_move_init` for class `0x85b5` under the `COPY` entry. Called only after the core BO move code has synchronized fences and created temporary VM mappings.

## Risks
The file notes class compatibility needs cleanup, so raw method constants may be hardware-specific. Chunking is page-based and assumes copy line limits are respected. Address selection depends on `old_reg`'s `nouveau_mem` carrying both temporary VMAs.

## Test/Build Signals
Runtime signal is accelerated copy selection on matching NVA3 hardware and stable BO migration under VRAM pressure. Build checks should include the raw push helpers and class symbol availability.
