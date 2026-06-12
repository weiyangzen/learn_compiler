# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/head.c

## Purpose
- Implements common allocation, lookup, and destruction helpers for NVKM display heads.
- Provides the shared list-management layer beneath generation-specific head function tables.

## Important APIs/Data Structures
- Exports `nvkm_head_find()`, `nvkm_head_del()`, and `nvkm_head_new_()`.
- Operates on `struct nvkm_head`, whose behavior is supplied by `struct nvkm_head_func`.

## Control Flow
- `nvkm_head_find()` linearly searches `disp->heads` for a matching head ID.
- `nvkm_head_new_()` allocates a head, stores function/display/id fields, appends it to `disp->heads`, and logs construction.
- `nvkm_head_del()` logs destruction, removes the list node, frees memory, and clears the caller pointer.

## Dependencies
- Depends on `head.h`, NVKM client infrastructure, and NVIF object/unpack headers.
- Requires the display's head list to be initialized by the display constructor.

## Integration Points
- Called by generation head constructors in `nv04.c`, `nv50.c`, `gf119.c`, and `gv100.c`.
- Head objects are iterated by display init, supervisor work, interrupt handlers, output state updates, and vblank paths.

## Risks
- List removal in `nvkm_head_del()` assumes the head was inserted; callers must not delete partially initialized objects.
- Lookup is ID-based and returns the first match, so generation constructors must avoid duplicate IDs.

## Test/Build Signals
- Build verifies generation head constructors match the helper signature.
- Runtime signals include debug construction/destruction logs, successful display init over head lists, and vblank/state access through head function tables.
