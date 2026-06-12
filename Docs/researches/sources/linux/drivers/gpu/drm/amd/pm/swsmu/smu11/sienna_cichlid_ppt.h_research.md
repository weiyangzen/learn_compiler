# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.h

## Purpose

This header exposes the Sienna Cichlid-family PPT setup entry point and defines small policy constants used by the SMU11.0.7-family power-management implementation.

## Important APIs/Data Structures

- `POWER_SOURCE_e` enumerates AC and DC power sources plus a count value. It mirrors the simple power-source selection used by this SMU family.
- `SIENNA_CICHLID_UMD_PSTATE_PROFILING_*`, `DIMGREY_CAVEFISH_UMD_PSTATE_PROFILING_*`, and `BEIGE_GOBY_UMD_PSTATE_PROFILING_*` define standard UMD profiling clocks for gfx, soc, and memory domains on each ASIC variant.
- `sienna_cichlid_set_ppt_funcs(struct smu_context *smu)` is the exported function used to install the Sienna Cichlid platform operation table.

## Control Flow

The header has no executable flow. `sienna_cichlid_ppt.c` uses the profiling constants while populating `smu->pstate_table` and provides the implementation of `sienna_cichlid_set_ppt_funcs()`. Platform dispatch code calls that function once it has matched a supported SMU11.0.7-family ASIC.

## Dependencies

The function declaration relies on `struct smu_context` being declared by the includer. The constants must match the clock units expected by `sienna_cichlid_populate_umd_state_clk()` and by the user-facing pstate/profile interfaces.

## Integration Points

This header integrates the Sienna Cichlid PPT implementation with the broader SWSMU platform selection layer. The profiling clock constants affect the UMD pstate values visible through AMDGPU power-management interfaces for Sienna Cichlid, Navy Flounder, Dimgrey Cavefish, and Beige Goby paths handled in the `.c` file.

## Risks

The profiling constants are static policy. Incorrect values can expose unsuitable standard UMD pstate clocks for a whole ASIC family. The local `POWER_SOURCE_e` must remain semantically aligned with firmware/common SMU power-source mappings if it is used by including code.

## Test/Build Signals

Build signals are successful compilation of `sienna_cichlid_ppt.c` and platform code using `sienna_cichlid_set_ppt_funcs()`. Runtime signals include expected standard UMD pstate clocks for MP1 IP 11.0.7, 11.0.11, 11.0.12, and 11.0.13 devices.
