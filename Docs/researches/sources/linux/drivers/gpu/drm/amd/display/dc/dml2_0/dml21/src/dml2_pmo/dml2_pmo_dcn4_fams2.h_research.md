# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.h

## Purpose

This header declares the DCN4 FAMS2 PMO interface used by the PMO factory and top-level optimization flow. It exposes helpers for p-state margin accounting, PMO lifecycle hooks, and strategy expansion.

## Important APIs/Data Structures

- `dcn4_get_vactive_pstate_margin` reports the minimum active latency-hiding margin for a plane mask.
- `dcn4_get_minimum_reserved_time_us_for_planes` reports the smallest reserved vblank time among selected planes.
- `pmo_dcn4_fams2_initialize` initializes a `struct dml2_pmo_instance`.
- `pmo_dcn4_fams2_optimize_dcc_mcache` optimizes display configuration pipe/ODM choices for DCC MCache admissibility.
- The vmin, p-state, and stutter triplets follow the PMO phase contract: `init_for_*`, `test_for_*`, and `optimize_for_*`.
- `pmo_dcn4_fams2_expand_base_pstate_strategies` turns a compact strategy list into per-stream permutations and DRR variants.

## Control Flow

- Callers obtain these functions through `dml2_pmo_create` or include the header directly for helper functions.
- Top-level code initializes PMO once, then repeatedly calls phase init/test/optimize hooks through function pointers in `struct dml2_pmo_instance`.
- Strategy expansion is invoked at PMO initialization time and can also be tested independently by passing explicit base strategy arrays.

## Dependencies

- Includes `dml2_internal_shared_types.h`, which defines all PMO phase parameter structs, `struct dml2_pmo_instance`, `struct dml2_pmo_pstate_strategy`, and `struct display_configuation_with_meta`.
- Forward declares `struct display_configuation_with_meta` even though the included shared header also defines it, keeping the public helper signatures clear.

## Integration Points

- `dml2_pmo_factory.c` consumes this header to install FAMS2 callbacks for DCN4-family projects.
- `dml2_top_soc15.c` reaches these functions indirectly through `struct dml2_pmo_instance`.
- Tests for p-state strategy behavior can include this header without needing to know the internal static strategy lists.

## Risks

- This is a narrow ABI between the PMO implementation and factory/top layers; parameter struct changes must be synchronized with `dml2_internal_shared_types.h`.
- The helper names expose DCN4-specific semantics, so reusing them for non-FAMS2 projects could encode the wrong timing assumptions.
- The header does not document units beyond names such as `_us`; callers must preserve microsecond/nanosecond conventions from the implementation.

## Test/Build Signals

- Build signal: factory and top code should compile when including this header and assigning every declared PMO function to function pointers.
- API signal: all phase functions return `bool`, matching the generic optimization loop contract.
- Direct test signal: strategy expansion should populate output counts and arrays without touching global state.
