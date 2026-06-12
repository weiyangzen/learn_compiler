# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo90b5.c

## Purpose
Provides Fermi `NV90B5` DMA copy-class BO migration.

## Important APIs/Data Structures
Exports `nvc0_bo_move_copy`. It uses `struct nouveau_mem` temporary VMA addresses, TTM resources, and raw push methods for `NV90B5`.

## Control Flow
The routine computes a page count from the destination resource and loops in chunks capped at 8191 pages. It emits source and destination upper/lower offsets, page pitches, line length/count, then launches via immediate method `0x0300` value `0x0110`.

## Dependencies
Depends on Nouveau BO/DMA/memory headers and `nvif/push906f.h`.

## Integration Points
Used by `nouveau_bo_move_init` for `COPY0`/`COPY1` class entries such as `0x90b5` and `0x90b8`. It runs on the copy-engine channel when one is available, otherwise the core move code may choose other engines or software fallback.

## Risks
Raw method constants make the class contract implicit. Copy completion is not managed locally; caller-side fences are required. The implementation assumes both VMA slots were populated in `nouveau_bo_move_prep`.

## Test/Build Signals
Runtime should show `MM: using COPY0` or `COPY1` on matching hardware. Stress BO migration and suspend/resume eviction to validate fence completion and data integrity.
