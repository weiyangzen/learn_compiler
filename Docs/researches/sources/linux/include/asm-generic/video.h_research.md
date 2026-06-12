# Research: sources/linux/include/asm-generic/video.h

## Purpose
Provides generic framebuffer page-protection and raw framebuffer I/O helpers for architecture `asm/fb.h` wrappers.

## Important APIs/Data Structures
Important macros/constants include `__ASM_GENERIC_VIDEO_H_`, `pgprot_framebuffer`, `video_is_primary_device`, `fb_readb`, `fb_readw`, `fb_readl`, `fb_readq`, `fb_writeb`, `fb_writew`, `fb_writel`, `fb_writeq`, `fb_memcpy_fromio`, `fb_memcpy_toio`, `fb_memset`. Important data structures/types include `device`. Important callable APIs include `pgprot_framebuffer`, `video_is_primary_device`, `fb_readb`, `fb_readw`, `fb_readl`, `fb_readq`, `fb_writeb`, `fb_writew`, `fb_writel`, `fb_writeq`, `fb_memcpy_fromio`, `fb_memcpy_toio`, `fb_memset_io`.

## Control Flow
The header installs defaults only when an architecture has not already defined them. `pgprot_framebuffer` maps framebuffer VMAs as write-combine, `video_is_primary_device` returns false, and `fb_read*`/`fb_write*`/copy/set helpers delegate to raw I/O routines suitable for framebuffer memory.

## Dependencies
Direct includes are `linux/io.h`, `linux/mm_types.h`, `linux/pgtable.h`, `linux/types.h`.

## Integration Points
Used by fbdev and DRM framebuffer code through architecture video/fb headers.

## Risks
Raw I/O access intentionally skips normal endian swapping and strict ordering. Architectures with special framebuffer attributes or primary-device detection must override these defaults.

## Test/Build Signals
Builds should validate all fallback helpers for architectures with and without 64-bit raw I/O. Runtime signs include correct framebuffer mapping attributes and working console/panic rendering.
