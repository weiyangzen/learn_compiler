# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/priv.h

## Purpose
- Defines the private NVKM display-engine function table and declares shared display lifecycle, supervisor, interrupt, user-object, and generation helper APIs.
- Acts as the internal hub connecting common display code, user classes, and generation-specific display variants.

## Important APIs/Data Structures
- `struct nvkm_disp_func` contains display lifecycle hooks, interrupt/error/supervisor hooks, event function pointer, resource count/constructor groups for windows/heads/DACs/SORs/PIORs, RAMHT size, root class, and a flexible `user[]` class table.
- `struct nvkm_disp_user` maps NVIF class IDs to constructors and optional `struct nvkm_disp_chan_user`.
- Declares constructors `nvkm_disp_ctor()`, `nvkm_disp_new_()`, `r535_disp_new()`, vblank helper `nvkm_disp_vblank()`, and user object constructors.
- Declares cross-generation helpers for NV50, GF119, GV100, TU102, and workaround functions.

## Control Flow
- This header is declarative; runtime flow is provided by display constructors and generation function tables that fill `struct nvkm_disp_func`.

## Dependencies
- Includes public display engine definitions and core enum helpers.
- Forward-declares head/output/DCB types to avoid pulling all generation headers into each file.

## Integration Points
- Included by nearly every file in this display directory.
- `nvkm_disp_func` tables in generation files are consumed by the common display constructor and user-class object creation.
- R535/GSP display construction uses the same function table shape for firmware-managed display paths.

## Risks
- The flexible `user[]` table is terminated by an empty entry; missing terminators would break class lookup.
- Function-table fields are optional by generation, so common code must check presence before use.
- This header accumulates broad cross-generation declarations; stale prototypes can create hard-to-localize build failures.

## Test/Build Signals
- Build coverage across all nouveau display generations is the primary signal.
- Runtime validation comes from successful display subdevice creation, resource enumeration, user class discovery, interrupts, vblank events, and GSP/non-GSP constructor selection.
