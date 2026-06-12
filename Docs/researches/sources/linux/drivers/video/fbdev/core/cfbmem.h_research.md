# Research: sources/linux/drivers/video/fbdev/core/cfbmem.h

## Purpose
This header provides the I/O-memory access abstraction used by the cfb packed-pixel drawing helpers. It represents framebuffer positions as bit addresses and reads/writes aligned machine words through fbdev I/O accessors.

## Important APIs and Data Structures
`struct fb_address` contains an I/O-memory base pointer and a bit offset. `fb_address_init()` aligns `info->screen_base` down to a machine-word boundary and records the starting bit displacement. `fb_write_offset()` and `fb_read_offset()` perform word writes/reads using `fb_writel`/`fb_readl` on 32-bit long builds or `fb_writeq`/`fb_readq` on 64-bit long builds.

## Control Flow
The header only defines inline helpers. Drawing code initializes an address once, moves or offsets it with helpers from `fb_draw.h`, then performs repeated word reads/writes through these functions.

## Dependencies
It depends on `struct fb_info`, I/O-memory pointer semantics, `BITS_PER_LONG`, `BITS_PER_BYTE`, `PTR_ALIGN_DOWN`, and fbdev's architecture-aware `fb_read*`/`fb_write*` primitives.

## Integration Points
`cfbcopyarea.c`, `cfbfillrect.c`, and `cfbimgblt.c` include this header before the shared copy/fill/image algorithms. It is the I/O-memory counterpart to system-memory helper headers used by `sys*` implementations outside this work item.

## Risks
The helper assumes `screen_base` can be safely aligned downward to a word boundary and accessed through I/O-memory operations. Incorrect use on RAM-backed framebuffers or platforms without suitable 64-bit I/O accessors can break. All higher-level bit offsets depend on `fb_address_init()` computing the initial bit displacement correctly.

## Test and Build Signals
Build signals include successful compilation of all cfb helpers on 32-bit and 64-bit architectures. Runtime signals are indirect: correct unaligned framebuffer starts, stable low-bpp drawing, and absence of I/O access faults during copy/fill/image operations.
