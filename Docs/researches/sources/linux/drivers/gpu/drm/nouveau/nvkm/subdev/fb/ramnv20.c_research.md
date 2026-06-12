# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv20.c

## Purpose
Provides the `nv20_ram_new` RAM constructor for this Nouveau legacy framebuffer family.

## Important APIs/Data Structures
Important functions:
- `nv20_ram_new`

## Control Flow
The constructor uses `0x001218` for SDRAM/DDR/GDDR type selection, `0x10020c` for size, and `0x100200` for partition count. It then calls either `nvkm_ram_new_()` or `nv40_ram_new_()` to attach the common RAM allocator state.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
The file is selected by the matching FB chipset function table through `struct nvkm_fb_func.ram_new` and feeds `base.c` oneinit with size/type/partition information.

## Risks
These small constructors encode board-family register meanings. Wrong type or size detection creates allocator bounds errors or incorrect memory timing assumptions.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
