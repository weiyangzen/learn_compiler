# Research: sources/linux/arch/x86/boot/video-vga.c

## Purpose
Implements the built-in VGA/EGA/CGA text-mode driver used for the common x86 setup menu and standard text modes.

## Important APIs/Data Structures
- Static mode tables `vga_modes`, `ega_modes`, and `cga_modes` enumerate the built-in text mode set.
- Helpers such as `vga_set_basic_mode`, `vga_set_8font`, `vga_set_14font`, `vga_set_480_scanlines`, and `vga_set_vertical_end` program fonts and CRT timing registers.
- `vga_set_mode` applies the requested built-in special mode and forces geometry overrides.
- `vga_probe` detects the adapter class and selects the matching built-in mode list.
- `vga_crtc` exposes the active VGA CRTC port base.

## Control Flow
The driver first detects whether the system is CGA/HGC, EGA, or VGA using BIOS queries and stores that classification in `adapter`. During mode setting it resets to a basic text mode, forces the requested geometry, and then applies any needed font or scanline programming for special modes like 80x43, 80x50, 80x60, or 80x28. The probe path is intentionally first because all later video code depends on the baseline adapter information it discovers.

## Dependencies
Depends on BIOS INT 10h services, VGA register helpers from `video.h`, and generic video dispatch from `video-mode.c`.

## Integration Points
This is the default and safest video driver in the setup subsystem. `video.c` expects it to run first so `adapter`, `orig_video_isVGA`, and the baseline text-mode capabilities are known before optional BIOS or VESA scans.

## Risks
The driver contains direct VGA register programming and BIOS assumptions that may not hold on unusual firmware or emulated adapters. It also overrides BIOS-reported geometry for some modes because BIOS behavior is known to be inconsistent.

## Test/Build Signals
Build signal is registration of the VGA driver and its linker-section entry. Runtime signal is working baseline text-mode switching and a usable setup menu on common VGA-compatible hardware.
