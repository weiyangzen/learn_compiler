# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bar/base.c

## Purpose
- Implements common BAR subdevice wrappers for BAR1/BAR2 VMM lookup/reset/init/fini and BAR flush dispatch.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_bar_flush`, `nvkm_bar_bar1_vmm`, `nvkm_bar_bar1_reset`, `nvkm_bar_bar2_vmm`, `nvkm_bar_bar2_reset`, `nvkm_bar_bar2_fini`, `nvkm_bar_bar2_init`, `nvkm_bar_fini`, `nvkm_bar_init`, `nvkm_bar_oneinit`, plus 1 more.
- Important tables/data include `nvkm_bar`.

## Control Flow
- Public wrappers fetch the BAR subdevice and dispatch BAR1/BAR2 init, fini, reset, VMM, and flush operations through `bar->func`.
- Subdevice init/fini call the chip hooks in BAR2 then BAR1 order where implemented.

## Dependencies
- Includes `priv.h`.
- Relies on NVKM subdev, VMM, GPU object, MMU, framebuffer, and timer infrastructure as indicated by the includes and function calls.

## Integration Points
- Provides BAR1/BAR2 VMM accessors used by memory managers, channels, display/software-engine semaphore paths, and GPU-object mapping code.
- Chip variants install `nvkm_bar_func` hooks used by the common BAR subdevice wrapper.

## Risks
- BAR VMM setup controls CPU-visible GPU address windows; wrong limits, page sizes, or bind registers can break object mapping globally.
- Flush/wait loops are hardware-specific and can hang or return too early if register masks drift.

## Test/Build Signals
- Build signals include BAR common code and the chip-specific BAR implementation selected by the device table.
- Runtime signals include BAR1/BAR2 VMM creation, flush completion, GPU-object mapping through BAR windows, and init/fini during suspend/resume.
