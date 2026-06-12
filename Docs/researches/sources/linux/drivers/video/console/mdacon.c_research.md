# Research: sources/linux/drivers/video/console/mdacon.c

## Purpose
This file implements a low-level MDA/Hercules monochrome text console, usually for a secondary ISA display head. It detects MDA-compatible memory and ports, initializes Hercules variants, and exposes a VT console driver.

## Important APIs and Data Structures
Global hardware state tracks mapped VRAM, VRAM length, columns, rows, I/O ports, cursor state, detected adapter type, and active foreground `vc_data`. `mda_lock` serializes I/O port register writes. The console implementation is `static const struct consw mda_con`.

Module parameters `mda_first_vc` and `mda_last_vc` select the virtual-console range. Boot-time `mdacon=` parsing provides similar control for built-in usage.

## Control Flow
`mda_console_init()` takes over the configured VT range using `do_take_over_console()`. The console startup maps MDA memory at `0xb0000`, sets register ports, detects adapter memory/VSYNC behavior, initializes Hercules-style adapters if needed, hides the cursor, and reports detected type.

Rendering writes converted attributes directly into text VRAM. Cursor callbacks program cursor location and shape registers. Blank either clears memory for plain MDA or toggles video output for Hercules. Scroll uses `scr_memmovew()` and `scr_memsetw()` over mapped VRAM.

## Dependencies
The driver depends on ISA/VGA memory mapping helpers, low-level port I/O, VT/console APIs, selection support, spinlocks, module parameters, and architecture `<asm/vga.h>`.

## Integration Points
It is selected by `CONFIG_MDA_CONSOLE`, which depends on `VGA_CONSOLE && ISA`. It integrates with the VT subsystem through `do_take_over_console()` and owns a configurable VC range, defaulting to consoles 13 through 16.

## Risks
Hardware detection writes test patterns to legacy memory and performs port probing, so it is inherently hardware-specific. Incorrect VC range parameters can prevent takeover or overlap expected consoles. The snapshot contains a duplicated `return 0;` inside disabled `TEST_MDA_B` code. Monochrome attribute conversion intentionally drops much color semantics.

## Test and Build Signals
Build on ISA-capable configurations with MDA as built-in and module. Runtime validation needs real or emulated MDA/Hercules hardware: detection logs, VC takeover, text output, cursor shapes, blank/unblank, scroll up/down, and module unload via `give_up_console()`.
