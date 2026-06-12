# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_plat_bufs.h

## Purpose
`hfi_plat_bufs.h` defines the platform buffer-requirement interface for Venus HFI platforms. It packages all geometry, codec, color-format, version, pipe-count, and encoder/decoder mode inputs needed by platform-specific buffer sizing code.

## Important APIs/Data Structures
The key structure is `struct hfi_plat_buffers_params`. Common fields include coded width/height, output width/height, V4L2 codec, HFI output and DPB color formats, HFI version, and number of VPP pipes. The union separates decoder inputs (`max_mbs_per_frame`, `buffer_size_limit`, `is_secondary_output`, `is_interlaced`) from encoder inputs (`work_mode`, `rc_type`, `num_b_frames`, `is_tenbit`).

The exported function is `hfi_plat_bufreq_v6(params, session_type, buftype, bufreq)`, which fills `struct hfi_buffer_requirements` for Iris2/HFI v6 style platforms.

## Control Flow
This header has no executable flow. Callers construct `hfi_plat_buffers_params` based on current Venus instance state, select a session type and HFI buffer type, then call the v6 buffer requirement function through the platform abstraction.

## Dependencies
The header depends on Linux fixed-width types, `enum hfi_version`, buffer type constants, and `struct hfi_buffer_requirements` from `hfi_helper.h`. The implementation is in `hfi_plat_bufs_v6.c` and is wired into `hfi_platform_v6.c`.

## Integration Points
The v6 platform table exposes this function as `hfi_plat_v6.bufreq`. Helper code can call the platform `bufreq` hook when firmware-provided buffer requirements need adjustment or replacement by platform formulas. Decoder and encoder setup use the resulting count, size, alignment, and buffer type requirements to allocate input, output, internal scratch, and persistent buffers.

## Risks
The union requires the caller to populate the correct branch for the selected session type. Incorrect color-format pairing between `hfi_color_fmt` and `hfi_dpb_color_fmt` changes output/DPB sizes. Missing or stale `num_vpp_pipes`, ten-bit, interlace, B-frame, or max macroblock inputs directly affect internal buffer sizes.

## Test/Build Signals
Compilation validates the public interface against `hfi_plat_bufs_v6.c` and `hfi_platform_v6.c`. Runtime signals include successful buffer requirement queries, sufficient internal buffer allocation, correct output minimum buffer counts, and absence of firmware allocation errors during stream start.
