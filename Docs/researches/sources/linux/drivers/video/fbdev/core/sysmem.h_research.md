# Research: sources/linux/drivers/video/fbdev/core/sysmem.h

## Purpose
This header defines low-level memory access helpers for fbdev drawing routines that operate on a framebuffer stored in normal virtual memory.

## Important APIs/Data Structures
`struct fb_address` tracks a word-aligned base pointer plus a bit offset into the framebuffer. `fb_address_init(struct fb_info *p)` derives that structure from `p->screen_buffer`. `fb_write_offset()` and `fb_read_offset()` write and read `unsigned long` words at word offsets from the aligned base.

## Control Flow
Callers initialize an `fb_address` from the framebuffer, then pass it to generic drawing code that reads and writes word offsets. The initialization aligns the base address down to an `unsigned long` boundary and stores the bit displacement from the original `screen_buffer`.

## Dependencies
The helpers depend on `struct fb_info`, `PTR_ALIGN_DOWN`, `BITS_PER_LONG`, and `BITS_PER_BYTE` being available from the including context. This header is intended for inclusion by fbdev core drawing implementation headers rather than standalone compilation.

## Integration Points
`sysimgblt.c` includes this header before the generic imageblit implementation. Other sys-memory drawing helpers can use the same access contract to share code with framebuffer operations that need bit-level addressing.

## Risks
Pointer arithmetic is performed on `void *` in the kernel style used here, and all access is cast to `unsigned long *`; callers must ensure the memory is virtual, mapped, and safe for native word access. Misusing these helpers with I/O memory would bypass the required I/O accessors.

## Test/Build Signals
Build signals are successful compilation of fbdev sys-memory drawing helpers that include this header. Runtime signals are correct drawing on virtual framebuffers, especially when `screen_buffer` is not naturally aligned to an `unsigned long` boundary.
