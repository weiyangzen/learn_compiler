# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/priv.h

## Purpose
Defines the private GR engine callback contract and shared exports used by generation-specific nouveau graphics-engine implementations.

## Important APIs/Data Structures
`struct nvkm_gr_func` is the key dispatch table. It includes lifecycle callbacks, interrupt/tile/TLB hooks, channel creation, object class lookup, unit reporting, context-switch hooks, and a flexible `sclass` array. The header declares `nvkm_gr_ctor()`, `nv04_gr_idle()`, shared bitfields, object binders, and NV50 error names.

## Control Flow
Each generation file creates a static `nvkm_gr_func` and passes it to a constructor. The generic GR layer invokes these callbacks for initialization, interrupts, tiling, channel objects, and class enumeration.

## Dependencies
Includes `<engine/gr.h>` and `<core/enum.h>`, and forward-declares framebuffer tile and channel types.

## Integration Points
This is the common private ABI between GR generation files and the generic NVKM engine framework.

## Risks
Changing callback signatures affects every GR implementation. The flexible `sclass` member requires generation tables to be correctly terminated.

## Test/Build Signals
Compilation across all GR files is the main signal. Runtime signal is that generic engine dispatch reaches the intended generation callbacks.
