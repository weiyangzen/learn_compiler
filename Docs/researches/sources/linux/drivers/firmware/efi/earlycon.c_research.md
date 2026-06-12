# Research: sources/linux/drivers/firmware/efi/earlycon.c

## Purpose
This file implements the `earlycon=efifb` boot console that writes text directly into the EFI framebuffer before normal console drivers are ready. It supports early remapping, optional persistent mapping for `keep_bootcon`, basic glyph rendering, scrolling, and reprobe when EFI primary-display data arrives late.

## Important APIs/Data Structures
Key APIs are `efi_earlycon_setup()` through `EARLYCON_DECLARE(efifb, ...)`, `efi_earlycon_write()`, and `efi_earlycon_reprobe()`. State includes framebuffer base/cache mode, `efi_fb`, selected font, cursor coordinates, and `efi_x_array[]` used to track scroll copy width per line.

## Control Flow
Setup verifies `sysfb_primary_display.screen` is EFI framebuffer video, computes 64-bit framebuffer base, requires 32 bpp, selects a font, initializes cursor state, and installs the console write callback. Early and late initcalls remap and unmap the framebuffer when needed. Writes render glyph rows directly, handle newlines/wrap, scroll upward when reaching the bottom, and clear the last scanlines.

## Dependencies
Dependencies include sysfb primary display handoff, early ioremap/memremap, font support, early console infrastructure, screen_info definitions, and memory write-combine/write-back mapping attributes.

## Integration Points
`efi-init.c` calls `efi_earlycon_reprobe()` when primary-display config table data is imported. Boot command line `earlycon=efifb` selects this console. It shares `sysfb_primary_display` with sysfb and firmware framebuffer drivers.

## Risks
The writer assumes 32-bit pixels and simple white-on-black rendering. Framebuffer mapping timing differs for normal early boot and `keep_bootcon`. Scroll width caching must not exceed line bounds. Wrong cache mode can hurt performance or correctness.

## Test/Build Signals
Build requires `CONFIG_EFI_EARLYCON`. Runtime signals are visible early boot text on EFI framebuffer, no output on non-EFI or non-32bpp framebuffers, and correct unmap behavior when the boot console unregisters.
