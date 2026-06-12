# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.h

## Purpose

This header declares the registration function for the SMU 15.0.0 PPT implementation. It exposes only the selection hook needed by the broader SWSMU initialization code and keeps the SMU 15.0.0 mappings and callback table private to the companion C file.

## Important APIs and Data Structures

The only exported API is `extern void smu_v15_0_0_set_ppt_funcs(struct smu_context *smu);`. The caller supplies a `struct smu_context`; the implementation installs `ppt_funcs`, feature and table maps, the APU flag, the SMU 15.0 driver-interface version, and message-control register settings.

The header does not define or include `struct smu_context`; it relies on prior includes from AMDGPU SMU code.

## Control Flow

No runtime control flow exists in the header. During ASIC/IP initialization, selection code calls the declared function when it identifies an SMU 15.0.0 target. After registration, generic SMU code dispatches into the installed callback table.

## Dependencies

The file depends on include guard `__SMU_V15_0_0_PPT_H__` and a visible declaration of `struct smu_context` in including translation units. The linked implementation must be present in the build, which is handled by the SMU15 Makefile fragment.

## Integration Points

This declaration connects platform selection to `smu_v15_0_0_ppt.c`. It avoids exposing firmware maps, table-transfer helpers, metrics handling, or performance-control internals to unrelated code.

## Risks

The main risk is build integration: callers must include the right SMU context declaration before this header, and the object file must be linked. A signature mismatch with the C file would be caught at compile or link time.

## Test and Build Signals

Successful compilation of SMU15 platform-selection code that includes this header validates the declaration. Successful AMDGPU link with `smu_v15_0_0_ppt.o` validates that the registration symbol is present.
