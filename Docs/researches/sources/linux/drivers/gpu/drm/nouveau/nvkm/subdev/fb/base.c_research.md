# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/base.c

## Purpose
Implements the common Nouveau framebuffer subdevice lifecycle, tile programming wrappers, BIOS memory-type decoding, VRAM setup, VPR memory unlock, sysmem flush-page allocation, and generic constructor/destructor flow.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_subdev_func nvkm_fb`
Important functions:
- `nvkm_fb_tile_fini`
- `nvkm_fb_tile_init`
- `nvkm_fb_tile_prog`
- `nvkm_fb_sysmem_flush_page_init`
- `nvkm_fb_bios_memtype`
- `nvkm_fb_intr`
- `nvkm_fb_oneinit`
- `nvkm_fb_mem_unlock`
- `nvkm_fb_vidmem_size`
- `nvkm_fb_init`
- `nvkm_fb_preinit`
- `nvkm_fb_dtor`
- `nvkm_fb_ctor`
- `nvkm_fb_new_`
Function-table hooks set in this file:
- `dtor`
- `init`
- `intr`
- `oneinit`

## Control Flow
Subdevice oneinit creates chipset RAM state, runs chipset oneinit, and initializes compression-tag allocation. Init initializes RAM, reprograms tile regions, programs the sysmem flush page, then runs chipset init/remapper/page/unknown hooks. Destruction unwinds MMU debug buffers, tile state, tag allocator, RAM state, VPR scrubber firmware, and DMA-mapped flush-page memory.

## Dependencies
Local includes and kernel/Nouveau headers used here: `priv.h`, `ram.h`, `core/memory.h`, `core/option.h`, `subdev/bios.h`, `subdev/bios/M0203.h`, `engine/gr.h`, `engine/mpeg.h`

## Integration Points
This is the central dispatcher for `struct nvkm_fb_func` hooks declared in `priv.h`; it integrates BIOS M0203 memory-type parsing, `nvkm_mm`, GR/MPEG tile notifications, Falcon VPR scrubber firmware, DMA mapping, and core subdevice lifecycle callbacks.

## Risks
The lifecycle sequence is order-sensitive: RAM must exist before VRAM allocation, tile registers must be initialized before engines consume them, and VPR scrub logic must tolerate missing firmware without corrupting protected memory state.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
