# Research: sources/linux/arch/x86/boot/video-mode.c

## Purpose
Provides the shared video-mode registry and selection logic used by setup and wakeup code. It probes registered video drivers, resolves mode numbers, and applies optional vertical-timing recalculation for VGA text modes.

## Important APIs/Data Structures
- Globals `adapter`, `force_x`, `force_y`, `do_restore`, and `graphic_mode` capture current video-selection state.
- `probe_cards` calls each registered `struct card_info` probe once per safe/unsafe scan class.
- `mode_defined` checks whether a concrete mode number is already present in the probed lists.
- `raw_set_mode` resolves a requested mode by menu index, canonical mode number, or resolution and then dispatches to the owning driver.
- `set_mode` normalizes aliases, invokes `raw_set_mode`, optionally recalculates VGA vertical timing, and stores the canonical mode number.

## Control Flow
At startup, callers probe safe card drivers first. When a mode is requested, `set_mode` normalizes magic aliases such as `NORMAL_VGA` and `EXTENDED_VGA`, calls `raw_set_mode` to search all probed driver lists, and if necessary allows exceptional unprobed mode ranges declared by drivers. If the chosen mode has the `VIDEO_RECALC` flag set, `vga_recalc_vertical` edits VGA CRTC registers to match the requested text-row count.

## Dependencies
Depends on the `video_cards` linker section defined by `video.h` and populated by the per-driver files, plus BIOS/VGA helpers for vertical recalculation.

## Integration Points
This file is the central dispatcher between `video.c` menu/UI logic and the concrete drivers in `video-vga.c`, `video-vesa.c`, and `video-bios.c`.

## Risks
Mode resolution accepts several encodings for the same request, so caller confusion around menu index versus canonical mode number is possible. The `VIDEO_RECALC` path also directly edits VGA registers and assumes text-mode semantics.

## Test/Build Signals
Build signal is successful aggregation of the video card table. Runtime signal is that requested mode numbers resolve consistently and the selected driver successfully switches the display.
