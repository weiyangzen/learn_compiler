# Research: sources/linux/drivers/video/console/sticon.c

## Purpose
This file implements the HP PA-RISC STI firmware text console. It uses STI firmware drawing operations for text, clearing, scrolling, and font conversion while presenting a Linux VT console.

## Important APIs and Data Structures
Global state includes `sticon_sti`, the active `struct sti_struct`, `font_data[MAX_NR_CONSOLES]`, and `vga_is_gfx` for mode-switch blanking. The console switch is `static const struct consw sti_con`.

Font management uses `struct sti_cooked_font`, STI raw font allocations, CRC-based duplicate detection, and helper macros for refcount/CRC fields.

## Control Flow
`sticonsole_init()` obtains STI ROM 0, initializes all consoles to the firmware default font, logs the device, and takes over all consoles. `sticon_init()` clears the screen, computes rows/columns from STI dimensions and font metrics, and sizes the VT.

`sticon_putcs()` draws characters with `sti_putc()` unless blanked or in graphics mode. `sticon_scroll()` calls `sti_bmove()` and `sti_clear()`. Font setting validates size/count/pitch, constructs an STI font object, converts it, shares existing fonts by CRC, clears with old metrics, installs the new font, resizes the VT, and optionally repaints.

## Dependencies
The driver depends on PA-RISC STI core APIs, VT/console APIs, font support, CRC32, low-memory allocations through `STI_LOWMEM`, and architecture page-zero console metadata. Kconfig selects `STI_CORE`, `FONT_SUPPORT`, and `CRC32`.

## Integration Points
It binds through module init rather than a bus driver, taking over consoles when STI firmware is present. It integrates with VT font ioctls and uses firmware-provided screen dimensions and drawing primitives.

## Risks
Font lifetime and refcount handling are central; mistakes can leak or free fonts still used by another console. The snapshot contains a duplicated assignment `cooked_font = font_data[i];`. The driver suppresses output when `console_blanked` or graphics mode is active, so mode tracking must stay correct. Allocations use STI low-memory constraints.

## Test and Build Signals
Build on PARISC with STI console enabled. Runtime tests should verify STI ROM detection, console takeover, text output, cursor rendering, blank/unblank with mode switches, scrolling, font set/default, duplicate font sharing, and cleanup on console deinit.
