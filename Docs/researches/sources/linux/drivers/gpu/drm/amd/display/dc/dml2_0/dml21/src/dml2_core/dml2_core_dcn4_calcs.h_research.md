# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.h

## Purpose
`dml2_core_dcn4_calcs.h` is the public declaration surface for the DCN4 DML2 core calculation layer. It exposes mode support, mode programming, watermark/register extraction, mcache/MALL allocation, FAMS2 programming, and small formatting helpers used by the architecture-specific core implementation.

## Important APIs/Data Structures
- Main entry points are `dml2_core_calcs_mode_support_ex()` and `dml2_core_calcs_mode_programming_ex()`, both operating on parameter bundles from `dml2_core_shared_types.h`.
- Register extraction APIs include `dml2_core_calcs_get_watermarks()`, `dml2_core_calcs_get_arb_params()`, `dml2_core_calcs_get_pipe_regs()`, stream/global sync programming getters, and cursor DLG register generation.
- Allocation and support outputs include `dml2_core_calcs_get_mcache_allocation()`, `dml2_core_calcs_get_mall_allocation()`, `dml2_core_calcs_get_plane_support_info()`, and `dml2_core_calcs_get_stream_support_info()`.
- FAMS2 APIs expose per-stream and global DMUB command programming for p-state methods.

## Control Flow
This header does not implement control flow. It defines the callable sequence expected by core users: run mode support, run mode programming, then query calculated programming artifacts from the internal mode library.

## Dependencies
It includes `dml2_core_shared_types.h` and forward declares register, support-info, DMUB/FAMS, and display configuration structures. The declarations depend on top-level DML2 display configuration and project-specific enums through the shared header.

## Integration Points
The core factory wires DCN4 projects to functions declared here through `dml2_core_dcn4.h`. DPMM later consumes calculated watermarks and mode-library state when mapping clocks and registers. PMO and MCG indirectly influence these calls through display config optimization and minimum clock tables.

## Risks
- Since this header is a narrow ABI between several DML2 layers, signature drift can break multiple project implementations at once.
- Most functions write through output pointers; callers must provide correctly sized arrays and initialized mode-library state.
- FAMS2 programming depends on p-state method selection and metadata produced outside this header.

## Test/Build Signals
Build coverage comes from any DCN4 DML2 compilation unit including this header. Functional signals are mode support/programming success, populated watermarks/registers, and valid per-plane/per-stream support data after the core pipeline runs.
