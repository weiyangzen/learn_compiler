# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.c

## Purpose

`dml21_utils.c` implements DML 2.1 helper logic for mapping DML programming results onto DC pipes, handling SubVP phantom streams/planes, accumulating MALL allocation sizes, programming global sync and pstate types, and building FAMS2 firmware programming records.

## Important APIs/Data Structures

- `dml21_helper_find_dml_pipe_idx_by_stream_id()` and `dml21_find_dml_pipe_idx_by_plane_id()` scan DML-to-DC mapping arrays.
- `dml21_get_plane_id()` encodes a plane as `(stream_index << 16) | plane_index`; `dml21_get_dc_plane_idx_from_plane_id()` extracts the low 16-bit plane index.
- `dml21_find_dc_pipes_for_plane()` resolves DML plane programming to DC main and phantom pipe arrays using callback-based stream, status, DPP pipe, and OPP head lookup.
- `dml21_program_dc_pipe()` copies DML DCHUB per-pipe register programming, sets unbounded request and DET size, updates DPPCLK, MALL allocation, global sync, and DC pstate type.
- `dml21_handle_phantom_streams_planes()` creates SubVP phantom streams and planes when DML programming requests them, then remaps DC pipes.
- `dml21_build_fams2_programming()` and its static helper build DMUB FAMS2 base/sub-state records, pipe masks, and global config.
- `dml21_is_plane1_enabled()` returns true for DML2 source formats from `dml2_420_8` through `dml2_rgbe_alpha`.

## Control Flow

Lookup helpers linearly scan fixed-size mapping arrays. Pipe resolution finds the DML stream index for a plane, maps that to a DC stream, retrieves the plane index, and asks callbacks for all DPP pipes for the main plane. If a paired SubVP stream exists, it also resolves phantom pipes for the same plane index.

Programming a pipe first copies global sync, computes a pipe register slice index from ODM and MPC slice callbacks, then copies either main or phantom pipe register sets. It updates pipe-local DPPCLK, tracks the maximum DPPCLK in the DC context, accumulates MALL allocation sizes for static-screen or SubVP cases, and assigns `p_state_type`.

Phantom handling iterates DML streams with enabled phantom programming, creates a phantom stream from the main stream, adjusts timing/source/destination fields from the DML phantom descriptor, clones each main plane into a phantom plane, and remaps DC pipes if anything was added.

FAMS2 programming clears prior DC FAMS2 storage, copies DML static state for eligible non-phantom streams, fills stream/plane/pipe masks from the DC context, adds SubVP phantom OTG and pipe masks when needed, and copies global config if any streams are active.

## Dependencies

The file includes DML2 internal shared/types, DML21 translation helpers, DML2 DC resource management, and DCN4 calculation headers. It depends on callback tables in `dml2_context->config`, including stream lookup, stream status lookup, OPP/ODM/MPC slice lookup, DPP pipe lookup, SubVP type lookup, phantom object creation/addition, and DC pipe remapping.

It also depends on DC `pipe_ctx`, `dc_state`, stream/plane status structures, DMUB FAMS2 unions, and DML2 per-plane/per-stream programming outputs.

## Integration Points

This implementation is called from `dml21_wrapper_fpu.c` after DML builds mode programming. It transfers DML outputs into DC pipe state (`hubp_regs`, `global_sync`, clocks, DET sizes, pstate type), updates DC bandwidth accounting (`mall_ss_size_bytes`, `mall_subvp_size_bytes`), and prepares firmware-facing FAMS2 data.

SubVP integration is callback-driven: phantom streams and planes are created by configured callbacks, then DML resource mapping is re-run so later programming can address phantom pipes.

## Risks

Many paths assume valid mapping arrays and non-null descriptors. For example, `find_valid_pipe_idx_for_stream_index()` dereferences `plane_programming[i].plane_descriptor` while scanning; stale or sparse programming arrays can fault if not initialized as expected.

The plane ID encoding limits the directly extractable plane index to 16 bits and assumes stream/plane array ordering remains stable throughout validation/programming.

Phantom stream and plane creation clones many fields from the main objects and overrides only selected timing/viewport fields. Any missing field needed by later DC code can leave phantom state inconsistent.

FAMS2 pipe masks are built by scanning all pipes and comparing stream IDs and plane pointers. Incorrect or duplicated pipe state can produce wrong firmware masks.

`dml21_is_plane1_enabled()` uses enum range assumptions; adding new source formats inside or near that range can change plane1 behavior.

## Test/Build Signals

Build coverage should compile the utility file with DML2 internal types, resource management, and DC/DMUB structures. Runtime signals should include correct pipe programming for single-DPP, MPC split, ODM split, and SubVP phantom cases; accurate MALL byte accounting; expected pstate type assignment; and correct FAMS2 stream counts, OTG IDs, pipe masks, and phantom pipe masks.
