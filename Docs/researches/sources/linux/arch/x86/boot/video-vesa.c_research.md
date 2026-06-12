# Research: sources/linux/arch/x86/boot/video-vesa.c

## Purpose
Adds VESA BIOS support to the setup video subsystem, covering both VESA text modes and, when configured, linear-framebuffer graphics modes plus EDID capture.

## Important APIs/Data Structures
- `vesa_probe` queries VBE controller info, walks the firmware mode list, and records supported text or graphics modes.
- `vesa_set_mode` validates a requested VESA mode, enables LFB for graphics modes, and stores text/graphics state.
- `vesa_dac_set_8bits`, `vesa_store_pm_info`, `vesa_store_mode_params_graphics`, and `vesa_store_edid` capture extra framebuffer and monitor metadata.
- Static `video_vesa` registers the VESA driver in the video-card linker section.

## Control Flow
The driver first calls VBE function `0x4f00` to confirm VESA presence and obtain the mode-list pointer. For each candidate mode it calls `0x4f01`, classifies text versus graphics based on mode attributes and memory layout, and records supported modes into heap-backed `mode_info` entries. During mode setting it re-fetches mode info, requests LFB for graphics modes, updates `graphic_mode`, and either forces text geometry or stores detailed framebuffer parameters and protected-mode/EDID metadata into `boot_params.screen_info`.

## Dependencies
Depends on BIOS INT 10h VESA functions, the packed structs from `vesa.h`, heap allocation support, and generic video-mode infrastructure.

## Integration Points
This file is the main path that populates framebuffer-style boot parameters for graphics boot. `video.c` later calls `vesa_store_edid()` after mode selection so monitor metadata can accompany the chosen mode.

## Risks
VESA BIOS implementations vary widely, so the attribute checks are necessarily heuristic. The driver also exposes graphics modes only when framebuffer support is configured, which avoids leaving users with an unusable screen but couples availability to build-time options.

## Test/Build Signals
Build signal is registration of the VESA card driver and optional EDID support under the relevant configs. Runtime signals are discovered VESA modes, successful LFB mode switches, and populated framebuffer/EDID fields in `boot_params`.
