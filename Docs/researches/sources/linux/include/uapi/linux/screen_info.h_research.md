# Research: sources/linux/include/uapi/linux/screen_info.h

## Purpose
`screen_info.h` defines the boot-time screen and framebuffer descriptor shared between firmware, early architecture setup, and console/framebuffer drivers. It captures legacy text-mode and graphics-mode details before full display drivers load.

## Important APIs/Data Structures
`struct screen_info` contains cursor position, video page, mode, dimensions, font height, framebuffer line length, capabilities, framebuffer base/size, color layout, VESA/EFI metadata, and extension fields. Constants classify video types such as MDA, CGA, EGA/VGA, VESA linear framebuffer, platform framebuffers, PowerMac, and EFI graphics. Capability flags include no-cursor, skip-quirks, and 64-bit framebuffer base support.

## Control Flow
Firmware or early boot code populates `screen_info`. Early console and framebuffer setup code consumes it to select text or graphics console behavior, derive framebuffer geometry, and hand off to later display drivers.

## Dependencies
The header depends on Linux fixed-width types. It is architecture-sensitive because firmware setup paths fill the structure differently across x86, EFI, and other platforms.

## Integration Points
Integration points include boot protocol code, `sysfb`, EFI framebuffer setup, vgacon/fbcon handoff, early printk/console paths, and platform display quirks.

## Risks
The structure is packed with legacy fields whose interpretation depends on `orig_video_isVGA` and capabilities. Incorrect 64-bit framebuffer base handling or line-length/color-field interpretation can produce broken early console output or memory corruption from wrong framebuffer mapping.

## Test/Build Signals
Signals include architecture UAPI builds, boot tests on VGA/VESA/EFI framebuffer systems, early console visibility, sysfb registration, and validation that framebuffer base/size/stride match firmware-provided mode information.

