# Research: sources/linux/arch/arm/mach-rpc/include/mach/uncompress.h

## Purpose
Implements Acorn-specific early decompressor console support by writing characters directly into video memory and programming the palette.

## Important APIs/Data Structures
- `struct param_struct` mirrors the legacy boot parameter block fields used when ATAGs are not in the modern format.
- `putc()` renders one character using `ll_write_char()` into `VIDMEM`; `flush()` is a no-op.
- `arch_decomp_setup()` discovers video/memory parameters from ATAGs or `param_struct`, initializes the character conversion table, and programs the palette.
- `palette_setpixel()` and `palette_write()` are raw VIDC palette MMIO macros.

## Control Flow
The decompressor calls `arch_decomp_setup()` first to discover screen geometry, choose 1bpp vs 4bpp character conversion, initialize palette registers, and verify that at least 4 MiB of RAM is present. After that, each `putc()` updates cursor coordinates and writes glyph data directly to screen memory.

## Dependencies
Depends on Acorn hardware/video addresses, ARM decompressor ATAG helpers, `ll_write_char()`, and the early boot memory map.

## Integration Points
Used only by the compressed-kernel boot path on RPC systems; it is separate from the normal runtime framebuffer driver.

## Risks
This code runs before the full kernel is up, so every address and boot-parameter assumption matters. If geometry or palette setup is wrong, early boot messages disappear or scribble random memory.

## Test/Build Signals
The practical signal is visible decompressor output during kernel boot on Acorn hardware.
