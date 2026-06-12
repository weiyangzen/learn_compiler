# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bar/priv.h

## Purpose
- Defines the private BAR function table and shared constructor prototypes used by BAR implementations.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `r535_bar_new_`, `nvkm_bar_ctor`, `nv50_bar_bar1_fini`, `nv50_bar_bar2_fini`, `g84_bar_flush`, `gf100_bar_bar1_fini`, `gf100_bar_bar2_fini`, `gm107_bar_bar1_wait`.
- Important local types include `struct nvkm_bar_func`.

## Control Flow
- This header has no standalone runtime flow; it shapes compilation by declaring state, callback tables, and helper prototypes used by companion C files.
- Control passes through whichever implementation installs the declared callbacks or includes the declared data.

## Dependencies
- Includes `subdev/bar.h`.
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
