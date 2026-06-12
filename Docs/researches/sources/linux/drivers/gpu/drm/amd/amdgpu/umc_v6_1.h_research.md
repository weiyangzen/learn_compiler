# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_1.h

## Purpose
This header defines UMC 6.1 topology, per-channel offsets, CE counter constants, and exported RAS/channel-index symbols.

## Important APIs/Data Structures
- `UMC_V6_1_CHANNEL_INSTANCE_NUM`, `UMC_V6_1_UMC_INSTANCE_NUM`, and `UMC_V6_1_TOTAL_CHANNEL_NUM` describe the 8x4 channel topology.
- `UMC_V6_1_PER_CHANNEL_OFFSET_VG20` and `_ARCT` encode per-channel register spacing for supported ASIC variants.
- CE counter macros define maximum, threshold, and initialization values.
- `umc_v6_1_ras` declares the RAS backend.
- `umc_v6_1_channel_idx_tbl` declares the channel remapping table.

## Control Flow
There is no runtime control flow. The header supplies constants and extern declarations consumed by UMC setup and the implementation file.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h` for AMDGPU types and SOC15 helper definitions.

## Integration Points
GMC/RAS setup code can select `umc_v6_1_ras` and install `umc_v6_1_channel_idx_tbl` in `adev->umc`. The implementation uses the constants to bound loops and initialize counters.

## Risks
- Topology constants must match the selected channel table and hardware generation.
- Per-channel offset differences between VG20 and Arcturus require setup code to select the correct offset.

## Test/Build Signals
- Build signal: users of `umc_v6_1_ras` and `umc_v6_1_channel_idx_tbl` must link against `umc_v6_1.c`.
- Runtime signal: total channel count should match the number of RAS channel iterations on supported hardware.
