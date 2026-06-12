# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.h

## Purpose
Defines the NV40 RAM wrapper structure and constructor helper shared by NV40-family RAM files.

## Important APIs/Data Structures
Data/function tables and macros:
- `__NV40_FB_RAM_H__`
- `nv40_ram`

## Control Flow
The header declares the container cast, cached PLL control/coefficient fields, and `nv40_ram_new_()` helper used after each variant determines memory type and size.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Included by NV40/NV41/NV44/NV49 RAM constructors so they can reuse the common NV40 reclocking implementation.

## Risks
The cached PLL fields are consumed by the programming path; using the wrapper without running the matching calc path would leave stale control values.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
