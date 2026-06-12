# Research: sources/linux/drivers/video/console/vgacon.c

## Purpose
This file implements the classic VGA/EGA/CGA/MDA text console. It detects firmware-provided text mode, maps legacy text VRAM, programs VGA CRTC/attribute/palette/font registers, and exposes the `vga_con` console switch.

## Important APIs and Data Structures
Global state tracks VGA lock, VRAM base/end/size, CRTC ports, dimensions, video type, palette/blank state, graphics-mode flag, 512-character-font mode, font height, scan lines, scrollback wrap state, and registered `screen_info`. The exported objects are `const struct consw vga_con` and `vgacon_register_screen()`.

Important helpers include `write_vga()`, `vga_set_mem_top()`, `vgacon_startup()`, `vgacon_init()`, `vgacon_cursor()`, `vgacon_doresize()`, `vgacon_switch()`, `vgacon_blank()`, `vgacon_do_font_op()`, `vgacon_font_set()`, `vgacon_resize()`, `vgacon_scroll()`, and `vgacon_save_screen()`.

## Control Flow
`vgacon_register_screen()` installs `vga_con` as the console switch once a valid `screen_info` is supplied. Startup rejects unsupported framebuffer/EFI/VGA16 modes, derives legacy memory and port addresses, requests I/O resources, maps VRAM, verifies memory with test patterns, normalizes palette for VGA color modes, records font/screen geometry, and falls back to dummy console when VGA text mode is unavailable.

Console callbacks render mostly by manipulating text VRAM and hardware origin rather than per-character drawing. Scrolling uses hardscroll by moving the CRTC start address when possible, with fallback handled by the VT core. Font operations temporarily remap VGA planes to access font memory and optionally switch 512-character mode. Blanking supports palette blanking, text memory clearing, and VESA sync suspend.

## Dependencies
The driver depends on VT/console APIs, screen info, VGA register helpers, low-level port I/O, resource management, raw spinlocks, selection support, and optional dummy console fallback. Kconfig restricts architecture support and selects aperture helpers when relevant.

## Integration Points
This is the default low-level text console on many x86-style systems. It interacts with `screen_info` from firmware/boot code, `dummy_con` fallback, VT unimap/font handling, boot parameter `no-scroll`, and display blanking policy through VESA modes.

## Risks
Direct hardware register programming and legacy memory probing are inherently fragile outside true VGA text modes. Hardscroll depends on VRAM size and origin bookkeeping. Font loading manipulates VGA planes and can affect attributes when toggling 512-character mode. The source snapshot contains duplicated assignments and an extra closing brace after `vgacon_do_font_op()`, which are build-breaking if present. `vgacon_clear()` and `vgacon_putcs()` are empty because normal VT text writes target VRAM directly, which can surprise readers.

## Test and Build Signals
Build on supported VGA-console architectures and with dummy console fallback. Runtime tests should cover boot text console detection, fallback when `orig_video_isVGA` is EFI/VLFB, cursor shapes, hardscroll and `no-scroll`, blank/unblank modes, palette restore, font set/get for 256 and 512 characters, resize constraints, and compiler diagnostics around the snapshot anomalies.
