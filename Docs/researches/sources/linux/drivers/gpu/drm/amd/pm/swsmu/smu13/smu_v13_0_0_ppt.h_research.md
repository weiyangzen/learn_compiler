# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.h

## Purpose
This header exposes the SMU13.0.0-family PPT registration entry point. It keeps the public surface small: callers only need a `struct smu_context` and invoke the registration function to install the large chip-specific `pptable_funcs`, mappings, driver interface version, and mailbox setup implemented in `smu_v13_0_0_ppt.c`.

## Important APIs/Data Structures
- `smu_v13_0_0_set_ppt_funcs(struct smu_context *smu)` is the sole exported API.
- The function is expected to assign `smu->ppt_funcs`, `smu->clock_map`, `smu->feature_map`, `smu->table_map`, `smu->pwr_src_map`, `smu->workload_map`, and `smu->smc_driver_if_version` in the implementation.
- No data structures are declared in this header; all chip-specific structures come from the implementation and related PMFW/PPTABLE headers.

## Control Flow
There is no local control flow. The control handoff is declarative: platform selection code includes this header, calls `smu_v13_0_0_set_ppt_funcs()`, and the implementation installs the SMU13.0.0 PPT operations before common SMU bring-up invokes those callbacks.

## Dependencies
The declaration depends on `struct smu_context` being visible from prior includes, usually via AMDGPU SMU headers. The header itself has only include guards and does not include dependencies directly.

## Integration Points
- ASIC dispatch code uses this declaration to select the SMU13.0.0/13.0.10 PPT implementation.
- The implementation binds common SMU helpers from `smu_v13_0.c` to chip-specific mappings and PMFW table formats.
- Downstream sysfs, metrics, fan, OD, reset, and RAS paths reach the implementation through the registered function table.

## Risks
- Because the header does not include the type definition for `struct smu_context`, include-order mistakes can cause build failures.
- Registration signature drift between this header and the implementation would break all chip-selection users at compile time.
- A caller that forgets to invoke the registration function will leave common SMU code without chip-specific callbacks and mapping tables.

## Test/Build Signals
- Build signal: unresolved symbol or prototype mismatch for `smu_v13_0_0_set_ppt_funcs` indicates registration API drift.
- Runtime signal: selected SMU13.0.0 hardware should expose the expected PPT callbacks, clocks, metrics, OD controls, and mailbox communication after registration.
- Negative signal: null `ppt_funcs` or missing mapping tables during SMU initialization points to a missed or failed call to this entry point.
