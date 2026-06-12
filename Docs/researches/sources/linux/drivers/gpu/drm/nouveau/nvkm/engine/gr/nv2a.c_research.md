# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv2a.c

## Purpose
Implements the NV2A graphics variant using NV20 shared infrastructure with an NV2A-specific context memory layout and class list.

## Important APIs/Data Structures
`nv2a_gr_chan_new()` allocates `0x36b0` bytes of instance memory in a `struct nv20_gr_chan` and seeds the PGRAPH context image. `nv2a_gr` supplies the `nvkm_gr_func`, and `nv2a_gr_new()` exports construction.

## Control Flow
The constructor delegates to `nv20_gr_new_()`. Channel creation writes generation-specific defaults, then inherited channel init/fini update the context table and unload active contexts.

## Dependencies
Includes `nv20.h`, `regs.h`, GPU object/memory helpers, and FIFO helpers. It reuses `nv20_gr_init`, `nv20_gr_intr`, `nv20_gr_tile`, and `nv04_gr_object`.

## Integration Points
Integrates NV2A into the same NV20-family path as NV25, exposing Celsius, swizzled surface, imageblit, and Kelvin-era classes.

## Risks
Hardware-specific context offsets dominate the file. Any mismatch with NV2A expectations can cause context-transfer failures or rendering corruption.

## Test/Build Signals
Build signal is reuse of NV20 exports. Runtime signal is stable context creation and no PGRAPH context-transfer timeouts on NV2A hardware.
