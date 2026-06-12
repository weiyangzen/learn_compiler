# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-disp.c

## Purpose
This file configures SOLO6x10 video input, video output, display windows, and motion-detection memory. It initializes capture/display timing for NTSC/PAL, clears motion tables in SDRAM, sets default motion thresholds, and shuts display state down on exit.

## Important APIs/data structures
- `solo_disp_init()` sets video dimensions/fps, configures input, motion, output, and enables per-channel windows.
- `solo_disp_exit()` disables display/zoom/freeze/windows/borders/rectangles.
- `solo_set_motion_threshold()` fills one channel's threshold table with a single value.
- `solo_set_motion_block()` writes a per-block threshold matrix for one channel.
- Internal helpers `solo_vin_config()`, `solo_vout_config()`, `solo_vout_config_cursor()`, `solo_motion_config()`, and `solo_dma_vin_region()` program registers and SDRAM-backed regions.

## Control flow
Initialization chooses 704 horizontal pixels and either 240 lines/30 fps for NTSC or 288 lines/25 fps for PAL. Input setup programs VCLK delays, active input regions, channel format, playback region, and page switching. Motion setup clears per-channel motion flags and working cache, writes default thresholds through P2M DMA, and programs motion address/control registers. Output setup programs encoder format, active/range registers, colors, display base, blank cursor, and channel enable mask.

## Dependencies
The file depends on `solo6x10.h` register macros and P2M DMA through `solo_p2m_dma()`. It uses V4L2 video type values indirectly through `solo_dev->video_type` and device/channel fields initialized in core and decoder setup.

## Integration points
`solo6x10-core.c` calls `solo_disp_init()` before V4L2 live capture and encoder initialization, so display dimensions and SDRAM layout feed later capture/encoder setup. Motion threshold APIs can be used by V4L2 controls or other companion modules.

## Risks
`solo_set_motion_threshold()` checks `ch > solo_dev->nr_chans`, allowing `ch == nr_chans`, which is likely out of range. Several comments describe undocumented or reference-driver-derived behavior, especially motion memory layout. P2M DMA failures in `solo_motion_config()` are ignored, so initialization can continue with uncleared or partially written motion tables.

## Test/build signals
Build requires `solo_p2m_dma()` and register macros. Runtime success includes visible live display/capture windows, correct NTSC/PAL dimensions, motion settings that can be adjusted, and no P2M errors during init. Tests should check all channel counts, PAL/NTSC modes, motion threshold APIs, and display cleanup on module removal.
