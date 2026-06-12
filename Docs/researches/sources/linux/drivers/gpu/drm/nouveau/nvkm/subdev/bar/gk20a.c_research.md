# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gk20a.c

## Purpose
- Registers the GK20A BAR variant by selecting GF100 lifecycle hooks and G84 flush behavior with Tegra-specific BAR limits.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `gk20a_bar_new`.
- Important tables/data include `gk20a_bar_func`.

## Control Flow
- Constructors install a chip-specific `nvkm_bar_func`; common BAR code later invokes oneinit/init/fini/flush and VMM accessors.
- BAR1/BAR2 setup allocates GPU objects or VMM state, writes bind registers, waits for completion, and tears down resources in reverse order.

## Dependencies
- Includes `gf100.h`.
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
