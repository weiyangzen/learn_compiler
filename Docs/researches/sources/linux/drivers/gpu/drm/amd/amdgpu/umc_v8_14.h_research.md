# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_14.h

## Purpose
This header defines UMC 8.14 topology and counter constants plus the exported `umc_v8_14_ras` backend declaration.

## Important APIs/Data Structures
- `UMC_V8_14_CHANNEL_INSTANCE_NUM` defines two channels per UMC instance.
- `UMC_V8_14_UMC_INSTANCE_NUM(adev)` maps UMC instance count to `adev->umc.node_inst_num`.
- `UMC_V8_14_TOTAL_CHANNEL_NUM(adev)` derives total channels from channel count and `gmc.num_umc`.
- `UMC_V8_14_PER_CHANNEL_OFFSET` and `UMC_V8_14_INST_DIST` define register spacing.
- CE counter macros define maximum, interrupt threshold, and init baseline.
- `umc_v8_14_ras` is declared for RAS setup.

## Control Flow
There is no executable control flow. The macros are used by setup and the implementation to size topology and initialize counters.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h` for AMDGPU device definitions and SOC helper context.

## Integration Points
GMC/RAS setup includes this header to install `umc_v8_14_ras`. The implementation uses the constants for register offset calculation and counter initialization.

## Risks
- `UMC_V8_14_UMC_INSTANCE_NUM(adev)` uses `node_inst_num`, so naming can be confusing if callers expect per-node UMC instance count.
- Total channel count depends on initialized GMC topology.
- The header exposes no address conversion constants because the backend is counter-only.

## Test/Build Signals
- Build signal: `umc_v8_14_ras` must resolve from `umc_v8_14.c`.
- Runtime signal: channel iteration count should match `UMC_V8_14_TOTAL_CHANNEL_NUM(adev)` on supported ASICs.
