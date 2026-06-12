# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/curs507a.c

## Purpose
This file implements 507a cursor immediate-channel behavior and shared cursor plane construction. It validates cursor plane state, prepares head cursor image metadata, emits cursor position/update methods, and creates the immediate channel object.

## Important APIs/Data Structures
- `curs507a_space()` waits for immediate-channel FIFO space.
- `curs507a_point()` and `curs507a_update()` emit hotspot and update methods.
- `curs507a_acquire()` validates cursor visibility, square dimensions, packed pitch, zero framebuffer offsets, supported layout, and format.
- `curs507a_prepare()` records cursor handle/offset in the head atom and requests core locking when the image changes.
- `curs507a_new_()` creates the DRM cursor plane and NVIF immediate object.

## Control Flow
Atomic check calls acquire/release to update `nv50_head_atom.curs`. If the cursor is visible, acquire validates geometry and delegates layout/format decisions to the head function table. Prepare marks the head cursor state dirty when the image address changes. Commit uses the immediate function table to emit point and update methods. Construction creates the cursor plane and maps the immediate object.

## Dependencies
It depends on cursor/core/head/window infrastructure, NVIF object/channel helpers, DRM atomic and FourCC APIs, NV507A method definitions, and head cursor layout/format callbacks.

## Integration Points
`curs507a_new()` is selected for NV50/G82/GT214 classes; `curs907a_new()` and `cursc37a_new()` reuse `curs507a_new_()` with different interlock or method tables. The cursor head state is later programmed by head commit code.

## Risks
Cursor constraints are strict: square displayed dimensions, no source offset, packed ARGB8888 image, and supported head layout. Mapping errors for the immediate object are not propagated after `nvif_object_map()`. Core locking is required when the image handle/offset changes.

## Test/Build Signals
Runtime signals include rejected invalid cursor geometry, correct ARGB8888 cursor display, smooth cursor movement through immediate methods, and successful image changes requiring core lock/update.
