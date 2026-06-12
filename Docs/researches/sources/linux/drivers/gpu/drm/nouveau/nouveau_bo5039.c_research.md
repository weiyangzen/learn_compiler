# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo5039.c

## Purpose
Implements NV50 `NV5039` M2MF BO migration, including support for pitch and block-linear tiled source/destination layouts.

## Important APIs/Data Structures
Exports `nv50_bo_move_m2mf` and `nv50_bo_move_init`. It consumes `struct nouveau_mem` VMA addresses attached during move prep, TTM old/new resources, and `NV5039` class method macros.

## Control Flow
The move routine reads temporary source and destination VMA addresses from `old_reg`'s `nouveau_mem`, checks kind values to determine whether each side is tiled, and copies in chunks up to 4 MiB. For each chunk it emits tiled or pitch layout state, upper/lower offsets, pitch, line length/count, format, notification, and no-op. Initialization binds the object, notifier ctxdma, and VRAM ctxdma handles.

## Dependencies
Depends on Nouveau BO/DMA/driver/memory headers, `nvif/push206e.h`, and `cl5039.h`.

## Integration Points
Selected by `nouveau_bo_move_init` for class `0x5039` when newer copy classes are not available. It depends on `nouveau_bo_move_prep` having created and mapped two VMAs for Tesla-and-newer resources.

## Risks
Tiled state must match `nouveau_mem.kind`; wrong kind or VMA ordering can copy the wrong layout. Chunk height is derived from a fixed stride of 64 bytes, so line-count programming must stay within class limits. Initialization assumes VRAM ctxdma handles are valid for both directions.

## Test/Build Signals
Compile with NV50 class headers. Runtime migration across VRAM/GART on NV50-family hardware should select `M2MF`, handle tiled BOs, and avoid memcpy fallback or push wait failures.
