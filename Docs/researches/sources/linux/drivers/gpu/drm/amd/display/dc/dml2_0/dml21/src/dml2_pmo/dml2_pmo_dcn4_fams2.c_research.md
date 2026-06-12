# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.c

## Purpose

This file implements the DCN4 FAMS2 policy/optimization module for DML2.1 PMO. It supplies optimization phases for DCC MCache admissibility, UCLK p-state support, dynamic ODM/Vmin, and stutter reserved-vblank tuning, plus helper logic for generating and validating p-state strategy permutations.

## Important APIs/Data Structures

- Public PMO entry points include `pmo_dcn4_fams2_initialize`, `pmo_dcn4_fams2_optimize_dcc_mcache`, `pmo_dcn4_fams2_init_for_vmin`, `pmo_dcn4_fams2_test_for_vmin`, `pmo_dcn4_fams2_optimize_for_vmin`, `pmo_dcn4_fams2_init_for_pstate_support`, `pmo_dcn4_fams2_test_for_pstate_support`, `pmo_dcn4_fams2_optimize_for_pstate_support`, and the stutter equivalents.
- Strategy data is carried by `struct dml2_pmo_pstate_strategy`, with built-in base lists for one through four displays and expanded lists stored in `pmo->init_data.pmo_dcn4`.
- Runtime PMO scratch state is in `pmo->scratch.pmo_dcn4`: stream-to-plane masks, expanded/candidate p-state strategies, timing groups, p-state metadata, latency indices, and stutter candidates.
- Exported helpers `dcn4_get_vactive_pstate_margin` and `dcn4_get_minimum_reserved_time_us_for_planes` summarize per-plane timing margin and reserved-vblank requirements for a stream/plane mask.
- P-state timing calculations use `struct dml2_pstate_meta`, `struct dml2_pstate_per_method_common_meta`, and method-specific fields for vactive, vblank, SubVP, and DRR.

## Control Flow

- Initialization stores SoC/IP/options pointers, sets ODM/MPC limits, FAMS2 refresh-rate bounds, and expands each base strategy list through `pmo_dcn4_fams2_expand_base_pstate_strategies`.
- DCC MCache optimization copies the display config, counts used/free pipes from core support info, and either increases MPC combine for failing planes or, in single-stream ODM cases, raises the stream ODM combine factor when there are enough free pipes.
- Vmin initialization marks unoptimizable streams based on dynamic ODM options, existing MPC combine, explicit stream disable flags, SVP constraints, horizontal timing divisibility, and non-DP encoders. Optimization then targets the stream with highest per-ODM pixel-clock load and tries higher ODM factors.
- P-state initialization builds timing groups, stream plane masks, vactive capability masks, per-stream p-state metadata, and SVP metadata, then filters expanded strategies through method cofunctionality and schedulability checks.
- P-state optimization walks candidate strategies and, if allowed after a failed candidate, increases the latency clock index. `setup_display_config` applies the selected strategy by setting plane overrides for vactive, vblank, SubVP, DRR, and FAMS2-required metadata.
- Stutter initialization builds reserved-vblank candidates from Z8 and normal stutter latencies when vblank periods are not too expensive. The optimizer raises every plane's reserved vblank time to the selected candidate.

## Dependencies

- Includes `dml2_pmo_factory.h`, `dml2_debug.h`, `lib_float_math.h`, and `dml2_pmo_dcn4_fams2.h`.
- Depends on DML2 shared model types from `dml2_internal_shared_types.h`, especially `display_configuation_with_meta`, `dml2_display_cfg`, SoC/IP capabilities, PMO options, and stage state structs.
- Uses local float helpers such as `math_ceil`, `math_floor`, and `math_max2`.
- Relies on core mode-support results for DPP/ODM counts, latency hiding margins, DSC state, MCache allocations, and SubVP support fields.

## Integration Points

- `dml2_pmo_factory.c` wires these functions into `struct dml2_pmo_instance` for DCN4 stage1, DCN42, and auto-DRR/SVP stage2 projects.
- `dml2_top_soc15.c` drives the functions as optimization phases in check/build mode programming.
- `setup_display_config` writes back DML display configuration overrides that are later validated by core mode support and converted into final programming.
- MCache and stutter outputs integrate through plane overrides and stage metadata consumed by core/DPMM/top programming.

## Risks

- Strategy expansion can overrun fixed candidate arrays if base-list sizes or expansion bounds change without updating `PMO_DCN4_*` constants.
- Many checks depend on exact timing arithmetic in lines, microseconds, and nanoseconds; unit mistakes can silently produce invalid p-state or stutter reservations.
- Some behavior is intentionally conservative, such as blocking vmin optimization for MPC-to-ODM transitions or non-DP encoders; relaxing it risks seamless-transition glitches.
- Candidate iteration is stateful in PMO scratch, so reentrancy or skipped init phases would corrupt optimization results.
- Several paths use `int` masks and fixed `DML2_MAX_PLANES` loops; larger display counts require coordinated constant and mask-width updates.

## Test/Build Signals

- Build signal: this file must compile with the DML2.1 include set and the factory assignments in `dml2_pmo_factory.c`.
- Unit-level signals include strategy expansion counts, p-state candidate generation for 1-4 streams, and vactive/vblank/SubVP/DRR schedulability decisions.
- Integration signals are successful `dml2_top_soc15_build_mode_programming` runs through MCache, p-state, Vmin, and stutter phases with expected stage success flags.
- Failure signals include false returns from PMO phase init/test/optimize calls, failed mode-support validation after a generated candidate, or MCache/stutter informative failures in final programming.
