# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/tvnv17.h

## Purpose
This header defines the shared state, norm metadata, helper macros, and PTV/TV encoder register accessors for NV17 internal TV support.

## Important APIs/Data Structures
- `struct nv17_tv_state` stores indexed TV encoder bytes, horizontal/vertical filter matrices, and selected PTV registers.
- `enum nv17_tv_norm` covers PAL/NTSC low-definition norms and HD/component norms.
- `struct nv17_tv_encoder` embeds `struct nouveau_encoder` and stores properties such as overscan, flicker, saturation, hue, TV norm, subconnector, and pin mask.
- `struct nv17_tv_norm_params` describes either low-definition TV encoder register tables or component TV DRM mode/register tables.
- Inline helpers `nv_write_ptv()`, `nv_read_ptv()`, `nv_write_tv_enc()`, and `nv_read_tv_enc()` abstract PTV MMIO and indexed TV encoder access.

## Control Flow
The header provides no standalone execution, but all NV17 TV paths use its conversion macros and accessors. Save/load code iterates over `struct nv17_tv_state`; mode-setting code selects norm parameters through `get_tv_norm()`; register macros write PTV and indexed TV encoder state.

## Dependencies
It depends on nouveau DRM device access through `nouveau_drm(dev)->client.device`, the register constants `NV_PTV_TV_INDEX`, `NV_PTV_TV_DATA`, and `NV_PTV_OFFSET`, and DRM display mode types.

## Integration Points
`tvnv17.c` owns encoder lifecycle and properties using `struct nv17_tv_encoder`. `tvmodesnv17.c` owns the norm tables and state update helpers declared here. The header bridges those two files around the same state image.

## Risks
The raw state image and register accessors assume fixed hardware register layouts. The macro `to_tv_enc()` depends on the `nouveau_encoder` embedding layout. Incorrect norm indexing would access the wrong union member in `nv17_tv_norm_params`.

## Test/Build Signals
Compile signals include all users agreeing on struct sizes and function declarations. Runtime signals are successful TV state save/load, correct property storage, and valid PTV reads/writes on NV17-class hardware.
