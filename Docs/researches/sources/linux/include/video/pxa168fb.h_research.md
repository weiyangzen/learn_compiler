# Research: sources/linux/include/video/pxa168fb.h

## Purpose
`pxa168fb.h` defines platform data, private state, pin-mode constants, dumb-panel lane mappings, and pixel-format constants for the Marvell PXA168 framebuffer controller.

## Important APIs/Data Structures
Interface constants describe dumb and smart panel pin modes, including SPI/GPIO variants. Dumb-mode constants describe RGB component allocation across external data lanes. Pixel-format constants cover RGB/BGR packed/unpacked, RGBA/BGRA, packed/planar YUV, pseudocolor, and UYVY. `DEFAULT_FB_SIZE` is an 800x480x32bpp buffer size. `struct pxa168fb_info` stores device, clock, fb_info, MMIO base, framebuffer DMA address, pseudo-palette, pixel format, and runtime flags. `struct pxa168fb_mach_info` stores platform ID, mode list, default pixel format, pin allocation, dumb-mode lane details, GPIO output bits, signal polarity flags, panel byte-swap flag, and active/enable flags.

## Control Flow
Platform code supplies `pxa168fb_mach_info` with modes and electrical configuration. The driver initializes clocks/MMIO/framebuffer state into `pxa168fb_info`, selects pixel format and pin allocation, programs GPIO/polarity/lane-swap settings, sets a mode from the provided modelist, and uses runtime flags to track blanked/active panel state.

## Dependencies
The header includes `<linux/fb.h>` and `<linux/interrupt.h>`, and references `struct device`, `struct clk`, `void __iomem`, `dma_addr_t`, and fixed-width integer types from kernel include context.

## Integration Points
It integrates board/platform data with the PXA168 framebuffer driver, fbdev mode lists, clock management, MMIO register programming, DMA framebuffer allocation, and panel electrical wiring.

## Risks
Pin allocation and dumb-mode fields are compact bitfields; invalid combinations can produce no output or swapped color lanes. Pixel-format constants encode swap semantics in bit positions, including `PIX_FMT_UYVY422PACK` as `0x1000 | PIX_FMT_YUV422PACK`; callers must preserve those bits. `DEFAULT_FB_SIZE` is only suitable for WVGA 32bpp and may underallocate larger modes if used blindly.

## Test/Build Signals
Build signals are successful PXA168 framebuffer and platform-data compilation. Runtime signals include clock enable, MMIO access, correct selected mode, expected color ordering, polarity/lane correctness, DMA framebuffer scanout, and blank/unblank transitions.
