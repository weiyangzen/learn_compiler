# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_common.h

## Purpose
This header defines small firmware-interface constants shared across multiple Rogue FWIF headers. It standardizes ABI alignment checks, data-master IDs, GPU utilization state IDs, and a safety limit for firmware/register-programmer writes.

## Important APIs/Data Structures
- `PVR_FW_ALIGNMENT_LSB` defines the low-bit mask used to require 8-byte granularity.
- `PVR_FW_STRUCT_SIZE_ASSERT(_a)` asserts that a shared structure size is 8-byte aligned.
- Data-master IDs: `PVR_FWIF_DM_GP`, `PVR_FWIF_DM_2D`, `PVR_FWIF_DM_TDM`, `PVR_FWIF_DM_GEOM`, `PVR_FWIF_DM_FRAG`, `PVR_FWIF_DM_CDM`, `PVR_FWIF_DM_RAY`, `PVR_FWIF_DM_GEOM2`, `PVR_FWIF_DM_GEOM3`, `PVR_FWIF_DM_GEOM4`, and `PVR_FWIF_DM_MAX`.
- GPU utilization states: `PVR_FWIF_GPU_UTIL_STATE_IDLE`, `ACTIVE`, `BLOCKED`, `NUM`, and `MASK`.
- `PVR_MAX_NUM_REGISTER_PROGRAMMER_WRITES` limits defensive register-programmer input size.

## Control Flow
There is no runtime flow. Other headers include these constants to index per-DM arrays, encode GPU utilization samples, and enforce compile-time structure alignment.

## Dependencies
The only include is `<linux/build_bug.h>` for static assertion support. The file otherwise stands alone and provides definitions consumed by the larger FWIF ABI.

## Integration Points
`pvr_rogue_fwif.h` uses `PVR_FWIF_DM_MAX` for HWR arrays, signature buffers, and per-DM recovery state, and uses the GPU utilization state constants in telemetry packing. The struct alignment macro is used to validate firmware-shared command structures.

## Risks
- Data-master numeric IDs are ABI values. Changing them would reorder per-DM arrays and command interpretation across host and firmware.
- `PVR_FWIF_DM_2D` and `PVR_FWIF_DM_TDM` intentionally share ID `1` depending on hardware features; callers must gate by feature rather than treat them as simultaneously distinct.
- The 8-byte alignment rule is necessary for shared host/firmware memory; bypassing it can cause firmware-side misreads on stricter processors.

## Test/Build Signals
- Build-time assertions using `PVR_FW_STRUCT_SIZE_ASSERT()` catch unaligned shared structures.
- Tests that report per-DM recovery, GPU utilization, and register configuration exercise these constants indirectly.
- Static review should verify new data masters or states update array sizes and masks consistently.
