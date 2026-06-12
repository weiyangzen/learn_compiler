# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.c

## Purpose

This file implements a DCN 2.0.1 HUBP adapter. It composes DCN10 and DCN20 helper functions into a generation-specific vtable for hardware that has DCN2-style prefetch, flip-control, cursor, DMDATA, and triple-buffer pieces, while retaining DCN1-style surface address, DCC, tiling, cursor position, blanking, and underflow behavior.

## Important APIs and Data Structures

- `dcn201_hubp_construct()` initializes `struct dcn201_hubp`, installs `dcn201_hubp_funcs`, and stores register/shift/mask table pointers.
- `hubp201_program_surface_config()` calls DCN1 helpers for DCC, tiling, size, and pixel format. It ignores the `rotation`, `horizontal_mirror`, and `compat_level` parameters.
- `hubp201_program_deadline()` delegates to `hubp1_program_deadline()`.
- `hubp201_program_requestor()` programs requestor expansion and request-size fields but intentionally omits PTE-related request fields.
- `hubp201_setup()` orders vready workaround, requestor programming, and deadline programming.
- `dcn201_hubp_funcs` selects a mixed implementation set from DCN1 and DCN2 helpers.

## Control Flow

Construction wires the generic HUBP interface to `dcn201_hubp_funcs`. A setup call enters `hubp201_setup()`, which invokes the DCN2 vready calculation, the local requestor routine, and DCN1 deadline programming. Surface configuration and flips mostly follow DCN1 paths, while interdependent timing, triple buffering, cursor attributes, DMDATA, and GSL flip control reuse DCN2 routines.

## Dependencies

The file includes `dcn201_hubp.h`, `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, and `basics/conversion.h`. It depends heavily on public functions declared by the DCN10 and DCN20 headers, plus register helper macros and DML/request structures.

## Integration Points

The local vtable is the integration contract for DCN201 resource creation. It exposes DCN201 as a normal `struct hubp` to the display core while hiding the hybrid implementation choices. It integrates with DCN2 DMDATA and triple-buffer callers but avoids programming unavailable PTE fields in the requestor path.

## Risks

- Ignoring rotation and horizontal mirror in `hubp201_program_surface_config()` is a meaningful generation-specific behavior; callers expecting DCN20-style rotation programming could get stale register state.
- The requestor path comments that PTE programming is not needed and only writes five fields per luma/chroma request config; using DCN20 validation assumptions here may report missing or mismatched fields.
- The vtable mixes `hubp2_cursor_set_attributes()` with `hubp1_cursor_set_position()`, so cursor state caching differs from full DCN20 behavior.
- Because many functions are inherited, regressions in DCN10/DCN20 helpers can affect DCN201 even when this file is unchanged.

## Test and Build Signals

Build success checks that the DCN201 register structs satisfy both DCN1 and DCN2 helper field requirements. Runtime validation should focus on the hybrid behavior: basic flips through the DCN1 address path, DCN2 prefetch/interdependent timing, DMDATA set/load/status, triple-buffer enablement, and requestor programming without PTE fields. Mode-set and cursor tests should verify that omitted rotation programming is intentional for this target.
