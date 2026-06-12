# Research: sources/linux/drivers/video/console/newport_con.c

## Purpose
This file implements the SGI Newport graphics console for IP22/GIO systems. It drives Newport registers directly to render text, clear regions, manage fonts, display a logo, and take over virtual consoles.

## Important APIs and Data Structures
Global state includes `npregs`, `newport_addr`, per-console `font_data`, logo/topscan state, cursor correction, screen size, and initialization state. The main console switch is `const struct consw newport_con`.

Important helpers include `newport_reset()`, `newport_get_screensize()`, `newport_get_revisions()`, `newport_render_background()`, `newport_clear_screen()`, `newport_putc()`, `newport_putcs()`, `newport_scroll()`, and font management helpers.

## Control Flow
The GIO driver probes device ID `0x7e`, reserves and maps Newport register memory, and takes over all consoles. Console startup verifies register access, initializes default fonts, resets hardware, reads revision and screen size, and marks initialization complete.

Text output clears the cell background and streams font bitmap rows to Newport drawing registers. Full-screen scrolling uses top-scan hardware wrapping; partial scrolling repaints changed cells from the VT buffer. Font setting imports 8x16 fonts, shares duplicates across consoles, and releases old font data.

## Dependencies
The driver depends on SGI GIO device support, Newport register definitions, low-level MMIO, VT/console APIs, Linux logo support, font helpers, and architecture page/I/O facilities. Kconfig restricts it to `SGI_IP22 && HAS_IOMEM`.

## Integration Points
It integrates as a `gio_driver` and as a VT console via `do_take_over_console()`. It uses the Linux logo subsystem when `CONFIG_LOGO_LINUX_CLUT224` is enabled and shares the VT font infrastructure.

## Risks
The driver supports only one Newport console (`npregs` singleton). Direct MMIO sequencing is timing- and hardware-sensitive. The source snapshot contains a duplicated `static void newport_get_revisions(void)` declaration and duplicated comment lines, which would be a build issue if not an artifact. Font sharing relies on reference counting through font helper APIs. Logo-active state suppresses clears until scrolling disables it.

## Test and Build Signals
Build for SGI IP22 with GIO and font support. Runtime tests require Newport hardware or a faithful emulator: probe and takeover, screen-size detection, text output, cursor placement, full and partial scrolling, font set/default paths, logo rendering, and remove cleanup of mapping and memory region.
