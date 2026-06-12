# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/priv.h

## Purpose
Defines the private `nvkm_fb_func` hardware hook table and shared framebuffer helper prototypes used by all listed chipset-specific FB files.

## Important APIs/Data Structures
Data/function tables and macros:
- `__NVKM_FB_PRIV_H__`
- `nvkm_fb`

## Control Flow
The header is declarative, but it defines the dispatch path followed by `base.c`: optional dtor, oneinit, init, remapper, page, unknown, interrupt, sysmem, vidmem, VPR, tile, and RAM-constructor hooks.

## Dependencies
Local includes and kernel/Nouveau headers used here: `subdev/fb.h`, `subdev/therm.h`

## Integration Points
It binds common helpers from NV10/NV20/NV30/NV40, GF100, GM200, GP100/GP102, TU102, and GA102 into a shared interface that individual chipset files mix and match.

## Risks
Because many chipset files reuse helpers across generations, a prototype or semantic change here can compile broadly but regress only specific hardware paths such as VPR scrub, big-page setup, or tile compression.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
