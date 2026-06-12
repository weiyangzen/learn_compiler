# Research: sources/linux/arch/sparc/kernel/btext.c

## Purpose
Implements a simple early-boot framebuffer text console for SPARC systems with PROM-discoverable display hardware.

## Important APIs/Data Structures
- `btext_find_display()` locates the PROM stdout display and initializes the console.
- `btext_initialize()` reads firmware display properties and sets global geometry/state.
- `btext_clearscreen()`, `btext_drawchar()`, `btext_drawtext()`, and `draw_byte_*()` render characters in 8/16/32-bit depths.
- `btext_console_write()` backs the registered `struct console btext_console`.

## Control Flow
Initialization resolves the PROM stdout package, checks that it is a `display`, reads dimensions/depth/pitch/address, clears the framebuffer, and registers a boot console. Runtime writes funnel through `btext_console_write()`, which emits text character-by-character, handling control characters, line wrapping, and either scrolling or the current wraparound policy controlled by `NO_SCROLL`.

## Dependencies
Depends on PROM property access, the built-in `font_sun_8x16`, simple framebuffer memory writes, and the Linux console registration API.

## Integration Points
Provides very early console output when `CONFIG_EARLYFB` selects `btext.o` in the Makefile, before richer console or framebuffer drivers are available.

## Risks
The implementation assumes a directly writable framebuffer address from firmware and contains only limited property handling; the comment explicitly notes missing PCI `reg` support. Depth-specific rendering code also assumes known packed formats.

## Test/Build Signals
Build signal is `btext.o` under `CONFIG_EARLYFB`. Runtime validation is visible early-boot console output on supported display hardware.
