# Research: sources/linux/arch/x86/boot/video.c

## Purpose
Provides the setup-time video user interface and screen-state preservation logic. It stores BIOS screen parameters, offers the interactive mode-selection menu, saves and restores text screens, and coordinates final mode choice with the registered video drivers.

## Important APIs/Data Structures
- `store_cursor_position`, `store_video_mode`, and `store_mode_params` capture the initial text or graphics mode state into `boot_params.screen_info`.
- `display_menu`, `get_entry`, and `mode_menu` implement the interactive `vga=ask`/scan workflow.
- `save_screen` and `restore_screen` preserve text-mode contents using heap storage and FS-segment copies.
- `set_video` is the public entry point called from setup `main`.

## Control Flow
`set_video` resets the heap, records the current mode parameters, saves the text screen, and probes safe video drivers. If the requested mode is `ASK_VGA`, it runs the interactive menu, optionally lets the user trigger unsafe probing with the `scan` keyword, and keeps retrying until `set_mode` succeeds. After final selection it stores the canonical mode number, captures EDID if possible, refreshes mode parameters, and restores the saved screen if appropriate.

## Dependencies
Depends on tty, printf, heap, FS-segment copy helpers, generic video-driver dispatch, and VESA EDID support.

## Integration Points
This file is the UI and orchestration layer over `video-mode.c` plus the VGA/VESA/BIOS backends. It is invoked once from `main.c` but determines the screen state the main kernel will inherit.

## Risks
Interactive BIOS-driven menus are inherently fragile on broken firmware, and unsafe scan mode can leave the display disturbed. The screen-restore path also depends on heap availability and only works for text modes.

## Test/Build Signals
Build signal is successful linkage with the video backends and tty helpers. Runtime signals are a functional `vga=ask` menu, correct screen preservation, and accurate mode metadata in `boot_params.screen_info`.
