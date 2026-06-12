# Research: sources/linux/drivers/staging/media/meson/vdec/codec_hevc_common.h

## Purpose
This header defines shared HEVC-block constants, buffer state, policy helpers, and exported function prototypes for Meson HEVC/VP9 decoding.

## Important APIs/Data Structures
- Parser skip constants and `VDEC_HEVC_PARSER_CMD_LEN` describe the HEVC parser command interface.
- `extern const u16 vdec_hevc_parser_cmd[]` exposes the parser microcommand array.
- `MAX_REF_PIC_NUM` defines the maximum number of reference-picture slots as 24.
- `struct codec_hevc_common` stores FBC buffer addresses, MMU header addresses, and the shared MMU map buffer.
- Inline helpers `codec_hevc_use_fbc()`, `codec_hevc_use_downsample()`, and `codec_hevc_use_mmu()` encode current output/bit-depth/platform decisions.
- Function prototypes export decode-head, buffer allocation/free, and MMU-map helpers.

## Control Flow
The inline helpers are used in codec setup/resume paths to decide whether to allocate compressed buffers, program MMU headers, and set decompression registers. The header itself has no standalone runtime path.

## Dependencies
It includes `vdec.h` for session and platform revision types and relies on DMA address types from included kernel headers transitively. Implementations are in `codec_hevc_common.c`.

## Integration Points
VP9 and HEVC codec files embed `struct codec_hevc_common` into their private state and call the exported helpers during source-change resume and frame setup. The parser command table is programmed into the HEVC parser engine by codec setup code.

## Risks
The policy helpers currently key FBC/downsample solely on 10-bit input, so output format support is intentionally incomplete. `MAX_REF_PIC_NUM` must remain consistent with hardware tables and caller arrays. Changes to AM21C/FBC policy affect memory allocation size, reference-table programming, and MMU map layout.

## Test/Build Signals
Successful linking of VP9/HEVC objects against the helper exports verifies declaration consistency. Runtime signals come from 10-bit streams requiring FBC/MMU and from old versus new platform revisions taking different code paths.
