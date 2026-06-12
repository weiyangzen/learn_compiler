# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_7.h

## Purpose
This header defines UMC 8.7 topology, counter constants, per-channel register spacing, and exported RAS/channel-table declarations.

## Important APIs/Data Structures
- `UMC_V8_7_CHANNEL_INSTANCE_NUM`, `UMC_V8_7_UMC_INSTANCE_NUM`, and `UMC_V8_7_TOTAL_CHANNEL_NUM` define the 8x2 topology.
- `UMC_V8_7_PER_CHANNEL_OFFSET_SIENNA` defines per-channel register spacing.
- `UMC_V8_7_CE_CNT_MAX`, `UMC_V8_7_CE_INT_THRESHOLD`, and `UMC_V8_7_CE_CNT_INIT` define GECC counter baseline behavior.
- `umc_v8_7_ras` declares the backend object.
- `umc_v8_7_channel_idx_tbl` declares the logical channel mapping table.

## Control Flow
There is no runtime control flow. Constants and externs are consumed by setup and implementation code.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h` for AMDGPU and SOC helper definitions.

## Integration Points
GMC/RAS setup uses this header to select `umc_v8_7_ras` and install the channel index table. The implementation uses the constants to bound loops and initialize counters.

## Risks
- The topology is fixed at 16 total channels and must match hardware setup.
- Per-channel offset naming is Sienna-specific; using it on a mismatched ASIC would read/write incorrect registers.

## Test/Build Signals
- Build signal: externs should resolve to definitions in `umc_v8_7.c`.
- Runtime signal: channel table dimensions should match the number of channels traversed by RAS queries.
