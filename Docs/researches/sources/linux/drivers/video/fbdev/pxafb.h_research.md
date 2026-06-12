# Research: sources/linux/drivers/video/fbdev/pxafb.h

## Purpose
`pxafb.h` defines private data structures, DMA channel/palette indices, overlay formats, helper macros, controller state constants, and resolution limits for the PXA framebuffer driver implemented in `pxafb.c`.

## Important APIs/Data Structures
- `struct pxafb_dma_descriptor` mirrors one LCD DMA descriptor: next descriptor address, source address, frame ID, and command/length.
- Palette indices `PAL_NONE`, `PAL_BASE`, `PAL_OV1`, `PAL_OV2`, and `PAL_MAX` identify palette DMA slots.
- DMA channel indices identify base/upper/lower/overlay/cursor/command channels and `DMA_MAX`.
- `struct pxafb_dma_buff` groups palette storage, smart-panel command buffer, and doubled palette/frame DMA descriptors used for branch updates.
- Overlay enums define `OVERLAY1`, `OVERLAY2`, and RGB/YUV overlay format IDs.
- `NONSTD_TO_XPOS()`, `NONSTD_TO_YPOS()`, and `NONSTD_TO_PFOR()` decode overlay position/format from `fb_var_screeninfo.nonstd`.
- `struct pxafb_layer_ops` and `struct pxafb_layer` describe overlay lifecycle callbacks, fb_info, usage, control registers, memory, branch completion, and parent pointer.
- `struct pxafb_info` is the main driver-private state used throughout `pxafb.c`.
- Controller action constants `C_DISABLE` through `C_STARTUP` drive the state machine.

## Control Flow
- This header has no executable control flow.
- Its constants and structures shape `pxafb.c` flows for mode setup, DMA descriptor creation, overlay registration/configuration, smart-panel command DMA, controller workqueue state transitions, IRQ completions, and PM/cpufreq handling.

## Dependencies
- Relies on kernel types declared before inclusion in `pxafb.c`, including `struct fb_info`, `struct device`, `struct clk`, `dma_addr_t`, completions, mutex/workqueue, regulators, notifier blocks, and platform `struct pxafb_mach_info`.
- Intended only as a private driver header, not a standalone public ABI.

## Integration Points
- Included by `pxafb.c`.
- Works with `"pxa3xx-regs.h"` register macros and `<linux/platform_data/video-pxafb.h>` platform definitions.
- Overlay `nonstd` encoding is the contract between userspace fbdev mode requests and driver overlay positioning/format.

## Risks
- The header embeds `struct fb_info` inside private structs, so lifetime/order assumptions matter during register/unregister paths.
- Overlay `nonstd` bit packing is untyped and easy for userspace to misencode.
- DMA and palette descriptor arrays are sized for doubled descriptors; index arithmetic in `pxafb.c` must stay within these bounds.
- `video_mem_phys` uses `unsigned long`, which is architecture-sensitive for physical addresses.

## Test/Build Signals
- Compile validation should include all `pxafb.c` config combinations that expose optional fields.
- Static checks should verify DMA/PAL indices never exceed `DMA_MAX * 2` or `PAL_MAX * 2`.
- Runtime validation is indirect through correct base framebuffer DMA, overlay DMA setup, branch completion, smart command buffer usage, and controller state transitions.
