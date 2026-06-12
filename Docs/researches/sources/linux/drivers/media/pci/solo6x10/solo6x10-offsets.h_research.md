# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-offsets.h

## Purpose
This header defines the fixed and computed SDRAM memory map used by SOLO6x10 display, OSD, motion, audio, capture, encoder reference, MPEG4/H.264, and JPEG buffers.

## Important APIs and Data Structures
The header is a macro-only contract. Key regions are `SOLO_DISP_EXT_ADDR/SIZE`, `SOLO_EOSD_EXT_ADDR/_SIZE/_AREA`, `SOLO_MOTION_EXT_ADDR/SIZE`, `SOLO_G723_EXT_ADDR/SIZE`, `SOLO_CAP_EXT_ADDR/_SIZE`, `SOLO_EREF_EXT_ADDR/_SIZE/_AREA`, `SOLO_MP4E_EXT_ADDR/_SIZE`, `SOLO_JPEG_EXT_ADDR/_SIZE`, and `SOLO_SDRAM_END`.

Several macros depend on `struct solo_dev` fields: `type`, `sdram_size`, and `nr_chans`. `SOLO_EOSD_EXT_SIZE()` differs between SOLO6010 and SOLO6110. Encoder and JPEG sizes are clamped to preserve per-channel minimums and cap each stream area at `0x00ff0000`.

## Control Flow
There is no runtime control flow in the header. The layout is evaluated by callers when programming hardware registers, issuing P2M transfers, validating SDRAM size, and computing frame-ring offsets.

## Dependencies
The header expects the includer to provide `clamp()` and a `struct solo_dev`-like object with required fields. It is included by `solo6x10-regs.h`, making the layout available throughout the driver.

## Integration Points
`solo6x10-p2m.c` uses `SOLO_SDRAM_END()` to reject undersized SDRAM after probing. Display capture reads from `SOLO_DISP_EXT_ADDR`; G.723 reads from `SOLO_G723_EXT_ADDR`; encoder code reads MPEG and JPEG payloads from `SOLO_MP4E_EXT_ADDR()` and `SOLO_JPEG_EXT_ADDR()`; motion and OSD helpers use their matching regions.

## Risks
Memory region overlap or under-allocation would corrupt unrelated hardware data, so all users depend on these macros staying mutually consistent. `__SOLO_JPEG_MIN_SIZE` is defined twice identically, which is harmless but easy to mis-edit. The capture-region size changes for 32 MB SDRAM, so low-memory boards exercise a different layout than larger boards.

## Test and Build Signals
Build checks macro syntax through every includer. Runtime signals include successful SDRAM detection in `solo_p2m_init()`, no "SDRAM is not large enough" error, stable display/audio/encoder operation, and valid wrap handling in MPEG/JPEG ring buffer reads.
