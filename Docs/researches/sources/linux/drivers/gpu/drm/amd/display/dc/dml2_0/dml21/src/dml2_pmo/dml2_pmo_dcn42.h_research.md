# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.h

## Purpose
`dml2_pmo_dcn42.h` declares the DCN42 PMO initialization and p-state support test callbacks.

## Important APIs/Data Structures
- Forward declares `struct dml2_pmo_initialize_in_out` and `struct dml2_pmo_test_for_pstate_support_in_out`.
- Declares `pmo_dcn42_initialize()` and `pmo_dcn42_test_for_pstate_support()`.

## Control Flow
No runtime control flow is implemented in the header.

## Dependencies
It includes `dml2_internal_shared_types.h`; the local forward declarations make the function signatures clear even if only pointers are needed.

## Integration Points
Factory or architecture setup code includes this header to wire DCN42 PMO callbacks. The implementation also relies on DCN4 FAMS2 helpers for strategy expansion.

## Risks
- Only initialization and p-state test are declared; other PMO stages must be supplied elsewhere or intentionally unsupported for DCN42.
- Header changes must stay synchronized with factory wiring and `dml2_pmo_dcn42.c`.

## Test/Build Signals
Successful compile and link validate the declarations. Runtime validation comes from DCN42 PMO initialization and p-state support tests against vblank-only strategy candidates.
