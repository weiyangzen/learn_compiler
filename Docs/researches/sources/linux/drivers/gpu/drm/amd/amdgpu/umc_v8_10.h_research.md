# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_10.h

## Purpose
This header defines UMC 8.10 topology constants, CE counter setup, normalized-address swizzle mapping macros, exported channel-index tables, and the `umc_v8_10_ras` declaration.

## Important APIs/Data Structures
- `UMC_V8_10_CHANNEL_INSTANCE_NUM` and `UMC_V8_10_UMC_INSTANCE_NUM` describe per-node topology.
- `UMC_V8_10_TOTAL_CHANNEL_NUM(adev)` computes enabled channels using `gmc.num_umc` and `gmc.m_half_use`.
- Counter macros define GECC max, threshold, and init values.
- `UMC_V8_10_NA_COL_2BITS_POWER_OF_2_NUM` and `UMC_V8_10_NA_C5_BIT` drive address expansion.
- `SWIZZLE_MODE_*` macros compose physical-address pieces from normalized address, channel count, channel index, and column bit.
- `umc_v8_10_channel_idx_tbl` and `_ext0` expose alternate channel mappings.

## Control Flow
The header has no runtime control flow. Its swizzle macros participate in `umc_v8_10_swizzle_mode_na_to_pa()` by calculating temporary, high, middle, low, and LSB address fragments.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h`. `UMC_V8_10_TOTAL_CHANNEL_NUM` depends on `hweight32()` and initialized GMC topology data.

## Integration Points
The implementation uses these macros for RAS address conversion and channel table declarations. GMC setup uses the exported `umc_v8_10_ras` and channel tables for matching hardware.

## Risks
- The threshold macro is named `UUMC_V8_10_CE_INT_THRESHOLD`, so typo-aware consistency is required in the init expression.
- Swizzle macros assume valid `col_bit` values; unsupported channel counts are handled in the C file but not by the macros themselves.
- Total channel count can change with disabled memory halves, so channel mapping must match the active memory configuration.

## Test/Build Signals
- Build signal: all table declarations should link to definitions in `umc_v8_10.c`.
- Runtime signal: swizzle-derived physical addresses should match known topology mappings for 6, 10, 12, 14, 16, 20, and 24 channel configurations.
