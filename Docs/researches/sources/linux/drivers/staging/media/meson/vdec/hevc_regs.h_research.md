# Research: sources/linux/drivers/staging/media/meson/vdec/hevc_regs.h

## Purpose
This header defines register offsets and bit masks for the Amlogic HEVC hardware block used by HEVC-family decoding paths such as VP9.

## Important APIs/Data Structures
- Assist registers cover MMU map address, mailbox interrupt control, and scratch registers `HEVC_ASSIST_SCRATCH_0` through `_N`.
- Parser registers cover stream control, shift engine, CABAC, parser commands, parser interrupts, picture size, LCU, skip commands, and swap buffers.
- Motion-prediction registers cover MPRED control, references, motion-vector address pointers, and POC state.
- MPP/ANC/SAO/deblock registers cover reference-table programming, decompression controls, MCRCC, deblock config/status, SAO output addresses/lengths, compressed body/header addresses, and MMU header addresses.
- `MPRED_CTRL0_*` masks describe specific motion-prediction controls.

## Control Flow
This file has no executable flow. The constants are passed to `amvdec_read_dos()` and `amvdec_write_dos()` by VP9 and HEVC-common code.

## Dependencies
It expects common bit macros such as `BIT()` to be visible from including compilation units. It is a shared register ABI header for HEVC-family source files.

## Integration Points
`codec_vp9.c` maps VP9 firmware scratch state onto HEVC assist scratch registers and programs parser, SAO, deblock, MPRED, and MMU registers through these definitions. `codec_hevc_common.c` uses decompression and reference-table registers.

## Risks
The register map is dense and hardware-specific. Bad offsets can corrupt reference tables, output addresses, compression headers, parser command execution, or motion-vector buffers. Duplicate/alias-like definitions such as deblock status/config sharing an address must match hardware documentation and caller expectations.

## Test/Build Signals
Compile signals include no missing macro references in HEVC-common and VP9 code. Runtime validation comes from VP9/HEVC streams successfully parsing headers, programming reference tables, outputting frames, and handling compressed/MMU paths on multiple SoC revisions.
