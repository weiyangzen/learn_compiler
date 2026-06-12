# Research: sources/linux/arch/m68k/include/asm/fbio.h

## Purpose
This header provides the SunOS-compatible framebuffer ioctl ABI and related framebuffer-type, colormap, cursor, WID, and mmap offset definitions used on m68k Sun-derived systems.

## Important APIs/Data Structures
Important structures include `fbtype`, `fbcmap`, `fbsattr`, `fbgattr`, `fbcursor`, `fb_wid_alloc`, `fb_wid_item`, `fb_wid_list`, `mdi_cfginfo`, `fb_clut_alloc`, `fb_clut`, `fb_clut32`, `fbcmap32`, and `fbcursor32`. Important ioctl namespaces include `FBIOGTYPE`, `FBIOPUTCMAP`, `FBIOGETCMAP`, `FBIOSCURSOR`, `FBIOGCURSOR`, `FBIO_WID_*`, `FFB_*`, `MDI_*`, and `LEO_*`. The header also exports mmap offsets for cg3/cg6/tcx/cg14/leo class framebuffers.

## Control Flow
There is no executable logic. User space and drivers communicate by filling the exported structs and issuing the defined ioctls, while mmap users rely on the offset constants to access the right hardware planes or register windows.

## Dependencies
It depends on `linux/compiler.h`, `linux/types.h`, and framebuffer-related types such as `struct fbcurpos` declared in surrounding framebuffer headers.

## Integration Points
It is a compatibility ABI layer between userspace framebuffer tools/X servers and Sun-style framebuffer drivers in the m68k tree.

## Risks
This is ABI-heavy code, so field layout and ioctl numbering stability matter. The presence of 32-bit compatibility structs shows that pointer-size handling is part of the contract and easy to get wrong.

## Test/Build Signals
Signals include successful compilation of framebuffer drivers and userspace headers, plus runtime correctness for colormap ioctls, cursor operations, WID management, and framebuffer mmap layouts.
