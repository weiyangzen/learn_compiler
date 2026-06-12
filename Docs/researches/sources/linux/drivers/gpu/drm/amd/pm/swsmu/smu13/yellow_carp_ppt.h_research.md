# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.h

## Purpose
This header declares the Yellow Carp SMU powerplay backend binder. It lets SMU selection code install the Yellow Carp-specific `pptable_funcs` implementation without exposing the internal mapping tables or helper callbacks.

## Important APIs and Data Structures
- `yellow_carp_set_ppt_funcs(struct smu_context *smu)` is the only exported API in the header.
- `struct smu_context` is referenced as the object to be populated by the implementation.
- The include guard `__YELLOW_CARP_PPT_H__` prevents duplicate declaration.

## Control Flow
The header has no runtime control flow. Inclusion makes the setter visible to the code that chooses an SMU backend for Yellow Carp APUs. The actual runtime path begins when that code passes the active `smu_context` to `yellow_carp_set_ppt_funcs`.

## Dependencies
It depends on external declarations for `struct smu_context`; this file deliberately does not pull in large AMDGPU headers. That keeps dependencies minimal but requires callers to include it in the normal SWSMU context.

## Integration Points
The header is the C-level boundary between generic SMU platform selection and `yellow_carp_ppt.c`. It avoids exporting internal Yellow Carp data structures and leaves all implementation detail in the C file.

## Risks
- Standalone inclusion can fail if `struct smu_context` has not been declared.
- A mismatch between this prototype and the implementation would break the SMU backend binding at compile time.
- Since only the setter is public, debugging integration requires inspecting the C file or the populated `smu_context`.

## Test and Build Signals
- Successful AMDGPU SWSMU compilation verifies the declaration is visible and matches `yellow_carp_ppt.c`.
- Runtime validation is indirect: Yellow Carp initialization must call the setter and then successfully use the installed callbacks for metrics, DPM, and power-gating operations.
