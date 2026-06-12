# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-enc.c

## Purpose
This file configures SOLO6x10 capture and hardware encode blocks for MPEG/JPEG operation. It programs capture memory, dimensions/scales, encoder OSD, JPEG quality profiles, MPEG encoder memory layout, reference buffers, motion settings, and channel compression enable defaults.

## Important APIs/data structures
- `solo_enc_init()` calls capture, MPEG, and JPEG configuration then disables per-channel scaling/compression enable bits.
- `solo_enc_exit()` disables per-channel capture scale and compression enables.
- `solo_osd_print()` renders channel OSD text with the VGA8x16 font into SDRAM and toggles OSD enable bits.
- `solo_s_jpeg_qp()` and `solo_g_jpeg_qp()` set/get per-channel JPEG quality profile on SOLO6110.
- Internal helpers `solo_capture_config()`, `solo_jpeg_config()`, and `solo_mp4e_config()` program the hardware blocks.

## Control flow
Capture setup writes capture base/page limits, bandwidth, multiple scaled dimension registers, progressive dimensions, clears OSD state, sets OSD options based on chip type, and zeroes each channel's OSD SDRAM through P2M DMA. JPEG setup programs quality tables, initializes per-channel QP bitmaps under `jpeg_qp_lock`, sets JPEG memory base/size, enables JPEG channels, and configures SOLO6110-specific timing. MPEG setup programs encoder block base/size, byte alignment/index insertion/motion mode, watermark/encryption disable, compression attributes, per-channel reference buffer bases, and chip-specific motion registers.

## Dependencies
The file depends on `solo6x10.h`, kernel font lookup, bit reversal, spinlocks, and P2M DMA. It consumes dimensions and channel count initialized by display/core and SDRAM layout macros from the SOLO header.

## Integration points
`solo6x10-core.c` calls `solo_enc_init()` after display, TW28 decoder, and V4L2 live capture setup, then initializes V4L2 encoder nodes in a companion file. Encoder IRQs are dispatched in core to `solo_enc_v4l2_isr()`, which relies on the hardware configured here. OSD APIs operate on per-channel encoder devices from the V4L2 encoder layer.

## Risks
If `find_font("VGA8x16")` fails, OSD updates return `-ENODEV`; Kconfig selects `FONT_8x16` to avoid that. `solo_capture_config()` silently returns if the OSD clear buffer allocation fails, leaving stale OSD memory but continuing init. JPEG QP is unsupported on SOLO6010 and returns a fixed profile. Several register settings are documented as undocumented/reference-driver-derived, making hardware regressions possible.

## Test/build signals
Build requires font, bitreverse, P2M, and SOLO register macros. Runtime success is indicated by V4L2 encoder nodes producing frames, OSD text appearing/disappearing per channel, JPEG QP controls taking effect on SOLO6110, and no encoder IRQ errors. Tests should cover SOLO6010 and SOLO6110, all channel counts, OSD strings up to `OSD_TEXT_MAX`, JPEG/MPEG capture, and cleanup disabling compression bits.
