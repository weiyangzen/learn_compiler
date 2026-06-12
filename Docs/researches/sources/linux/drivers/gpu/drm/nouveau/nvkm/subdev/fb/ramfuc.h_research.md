# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramfuc.h

## Purpose
Provides inline helpers for building PMU `memx` scripts used by RAM reclocking and memory training routines.

## Important APIs/Data Structures
Data/function tables and macros:
- `__NVKM_FBRAM_FUC_H__`
- `ram_init`
- `ram_exec`
- `ram_have`
- `ram_rd32`
- `ram_wr32`
- `ram_nuke`
- `ram_mask`
- `ram_wait`
- `ram_nsec`
- `ram_wait_vblank`
- `ram_train`
Important functions:
- `ramfuc_stride`
- `ramfuc_reg2`
- `ramfuc_reg`
- `ramfuc_init`
- `ramfuc_exec`
- `ramfuc_rd32`
- `ramfuc_wr32`
- `ramfuc_nuke`
- `ramfuc_mask`
- `ramfuc_wait`
- `ramfuc_nsec`
- `ramfuc_wait_vblank`
- `ramfuc_train`
- `ramfuc_train_result`
- `ramfuc_block`
- `ramfuc_unblock`

## Control Flow
`ramfuc_init()` opens a memx sequence, register wrappers cache per-sequence values, mask/write helpers emit conditional MMIO operations, wait/nsec/vblank/train/block helpers append PMU commands, and `ramfuc_exec()` finalizes or discards the sequence.

## Dependencies
Local includes and kernel/Nouveau headers used here: `subdev/fb.h`, `subdev/pmu.h`

## Integration Points
GT215, GF100, and GK104 RAM code use these wrappers to move sensitive timing changes into PMU-executed scripts instead of direct CPU-side register twiddling.

## Risks
Cached register data is keyed by sequence number; forgetting to nuke or refresh a register can skip required writes. Executing malformed training or PLL scripts can hang memory access.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
