# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-rbsp.c

## Purpose
This file implements bit-level RBSP reading and writing for NAL units. It handles fixed-width bits, unsigned and signed Exp-Golomb codes, trailing alignment, and H.264/H.265 emulation-prevention byte insertion/removal.

## Important APIs/Data Structures
The public API is the `rbsp_*` family declared in `nal-rbsp.h`, with exported operation tables `write` and `read`. Internal helpers include `rbsp_read_bit()`, `rbsp_write_bit()`, `rbsp_read_bits()`, `rbsp_write_bits()`, `rbsp_read_uev()`, `rbsp_write_uev()`, `rbsp_read_sev()`, and `rbsp_write_sev()`. `EMULATION_PREVENTION_THREE_BYTE` models the inserted `0x03` byte at bit granularity.

## Control Flow
`rbsp_init()` resets position and error state. Read/write operations walk bit by bit through the buffer, update `num_consecutive_zeros`, and insert or discard emulation-prevention data when 22 consecutive zero bits would otherwise create start-code ambiguity. Wrapper functions stop after the first error. `rbsp_trailing_bits()` writes or reads the stop-one bit and byte-alignment zeros.

## Dependencies
The implementation depends on kernel bit/byte helpers, `ilog2()`, V4L2 control headers for shared build context, and `nal-rbsp.h`. It is directly called by H.264 and HEVC NAL conversion files.

## Integration Points
`nal-h264.c` and `nal-hevc.c` use this engine to serialize and parse VPS/SPS/PPS/filler syntax. `allegro-core.c` relies on those helpers to prepend codec parameter NAL units to encoded IDR/I frames.

## Risks
Boundary checking is critical: bit position is converted to byte offsets and returns `-EINVAL` when the buffer is exhausted. The emulation-prevention logic depends on precise zero counting and can break generated elementary streams if altered. `rbsp_read_uev()` can loop until a one bit or end-of-buffer error, so malformed inputs must be bounded by correct `size`.

## Test/Build Signals
Compilation under `CONFIG_VIDEO_ALLEGRO_DVT` verifies linkage. Runtime signals include successful generation of filler data that exactly fills requested stream gaps and successful parse/write returns from the NAL helpers rather than `-EINVAL`.
