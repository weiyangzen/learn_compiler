# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.h

## Purpose

`dml21_utils.h` declares helper functions for DML 2.1 pipe lookup, plane identity, DC pipe programming, MALL allocation, SubVP phantom stream/plane handling, FAMS2 programming, and plane1 format detection.

## Important APIs/Data Structures

- Lookup helpers find DML pipe indexes by stream ID or plane ID and derive DC plane indexes from encoded plane IDs.
- `dml21_find_dc_pipes_for_plane()` resolves DML plane programming back to main and phantom DC pipe arrays.
- `dml21_program_dc_pipe()` copies DML per-pipe programming into a DC `pipe_ctx`.
- `dml21_pipe_populate_global_sync()` and `dml21_set_dc_p_state_type()` support global sync and pstate programming.
- `dml21_handle_phantom_streams_planes()` creates SubVP phantom state in a DC context.
- `dml21_build_fams2_programming()` copies DML FAMS2 programming into DC/DMUB-facing bandwidth state.
- `dml21_is_plane1_enabled()` classifies DML2 source formats that require a second plane.

## Control Flow

The header itself has no runtime control flow. It forward-declares DC and DML types and exposes utilities implemented in `dml21_utils.c`.

## Dependencies

The declarations reference `dc`, `dc_state`, `dc_plane_state`, `pipe_ctx`, `dc_dmub_srv`, `dml2_context`, DML2 register structs, and DML2 source-format enums. Implementations depend on DML21 translation helpers and DML2 resource-management callbacks.

## Integration Points

These helpers are used by DML21 wrapper code after DML has built mode programming. They connect DML programming arrays to actual DC pipes, update per-pipe register fields and MALL state, synthesize SubVP phantom objects, and prepare FAMS2 data for firmware.

## Risks

Most APIs depend on mapping arrays populated earlier by translation and resource mapping. If mapping is stale, pipe and plane lookup can program the wrong `pipe_ctx`.

Several APIs accept arrays sized by `__DML2_WRAPPER_MAX_STREAMS_PLANES__`; callers must pass arrays of that size and handle zero-pipe returns.

## Test/Build Signals

Useful signals include successful compile/link with the DML21 wrapper and runtime validation that DML programming reaches the correct DC pipes for single-pipe, MPC, ODM, and SubVP phantom cases. FAMS2 and plane1-format tests are also important because they drive firmware and mcache behavior.
