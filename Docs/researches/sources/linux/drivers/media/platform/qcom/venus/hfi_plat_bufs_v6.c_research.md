# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_plat_bufs_v6.c

## Purpose
`hfi_plat_bufs_v6.c` computes HFI buffer requirements for v6/Iris2-style Venus hardware. It replaces generic firmware counts and sizes with detailed platform formulas for compressed input, raw output, encoder bitstream output, decoder scratch/persist buffers, and encoder scratch/persist buffers.

## Important APIs/Data Structures
The public API is `hfi_plat_bufreq_v6()`. Internally, `bufreq_dec()` and `bufreq_enc()` fill `struct hfi_buffer_requirements` based on session type and buffer type. `struct dec_bufsize_ops` and `struct enc_bufsize_ops` map each codec to scratch, scratch1, scratch2, and persist sizing functions.

The file defines many codec-specific size helpers for H.264, HEVC, VP8, VP9, MPEG2 decode and H.264, HEVC, VP8 encode. Constants cover UBWC tile sizes, DMA alignment, line-buffer dimensions, command buffer limits, CABAC/bin-buffer ratios, frame concurrency, HDR metadata payloads, and Venus alignment requirements.

## Control Flow
`hfi_plat_bufreq_v6()` dispatches to decoder or encoder logic. Both paths initialize common buffer requirement fields: type, region size, count, hold count, contiguous flag, and 256-byte alignment. Decoder input sizes come from `calculate_dec_input_frame_size()`, output sizes come from raw frame-size helpers, and internal types call the codec-selected operation table. Encoder input uses raw frame size, output uses `calculate_enc_output_frame_size()`, and internal buffer types use encoder operation callbacks.

Decoder output count is codec-specific: MPEG2/VP8 use smaller counts, VP9 uses 11, and H.264/HEVC default higher. The final minimum output count is the max of driver policy and firmware-provided count. Encoder output count uses `MIN_ENC_OUTPUT_BUFFERS`.

## Dependencies
The implementation depends on HFI buffer type/version macros, V4L2 pixel formats, Linux alignment helpers, size constants, and `venus_helper_get_framesz_raw()`. It uses `hfi_bufreq_get_count_min()`, `hfi_bufreq_set_count_min()`, and `hfi_bufreq_set_hold_count()` to abstract version-specific requirement fields.

## Integration Points
`hfi_platform_v6.c` installs `hfi_plat_bufreq_v6` as the v6 platform buffer-requirement callback. Decoder configuration in `vdec.c` validates firmware/platform output requirements against computed output sizes and later allocates internal buffers through helper code. Encoder setup, although not in this file set, follows the same platform hook.

## Risks
The file is formula-heavy and sensitive to overflow, alignment, and codec mode inputs. A wrong width/height alignment, `num_vpp_pipes`, ten-bit flag, work mode, B-frame count, or interlace flag can under-allocate firmware internal buffers. Some formulas encode hardware-specific magic constants with little local validation. Unsupported codec selection returns `-EINVAL`, while unknown buffer types produce size zero, so callers must reject inappropriate zero-sized allocations when needed.

## Test/Build Signals
The build must compile `hfi_plat_bufs_v6.o` through the Venus Makefile path and link it with `hfi_platform_v6.o`. Runtime validation signals include successful stream start on v6 hardware, no firmware buffer allocation/resource errors, correct VP9 minimum capture count, successful 8-bit and 10-bit UBWC paths, and stable decode/encode at HD, 4K, and larger capability-limit resolutions.
