# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.c

## Purpose

This file implements the SOC15 top-level DML2.1 orchestration layer. It initializes component instances, runs staged display configuration optimization, validates and assigns MCache state, builds final mode programming, and exposes the SOC15 `struct dml2_top_funcs` table.

## Important APIs/Data Structures

- Public functions are `dml2_top_soc15_initialize_instance`, `dml2_top_mcache_calc_mcache_count_and_offsets`, `dml2_top_mcache_assign_global_mcache_ids`, `dml2_top_mcache_validate_admissability`, and `dml2_top_soc15_build_mcache_programming`.
- Static top callbacks are `dml2_top_soc15_check_mode_supported` and `dml2_top_soc15_build_mode_programming`.
- Optimization is expressed through `struct optimization_phase_params` and phase-local state in `struct dml2_optimization_phase_locals`.
- MCache programming uses `struct dml2_mcache_surface_allocation`, `struct dml2_hubp_pipe_mcache_regs`, and top MCache parameter structs from `dml2_internal_shared_types.h`.
- `soc15_funcs` binds check, build, and MCache programming callbacks into `struct dml2_instance`.

## Control Flow

- Initialization clears the instance, copies SoC/IP/options, creates MCG/DPMM/core/PMO components through their factories, builds the minimum clock table, initializes core and PMO, then installs `soc15_funcs`.
- `dml2_top_soc15_check_mode_supported` performs base core mode support, attempts the MCache phase, maps requirements to SoC DPM states through DPMM, and reports support only if MCache succeeded.
- `dml2_top_soc15_build_mode_programming` starts with speculative low-clock mode support, falls back to unoptimized support and a latency clock search if needed, then runs phases for MCache, UCLK p-state, Vmin, and stutter before DPMM mapping, core mode programming, watermark mapping, and informative population.
- Generic optimization loops call phase init/test/optimize hooks and re-run core mode support on each generated candidate. A specialized phase-1 loop binary-searches the minimum latency clock index.
- MCache helpers calculate per-plane allocations via core, assign global cache IDs, validate viewport/cache-slice admissibility, and build per-pipe register programming for main and MALL paths.

## Dependencies

- Includes SOC15 header, MCG/DPMM/core/PMO factories, `lib_float_math.h`, and `dml2_debug.h`.
- Depends on component function pointers: core `mode_support`, `mode_programming`, `populate_informative`, `calculate_mcache_allocation`; DPMM `map_mode_to_soc_dpm` and `map_watermarks`; PMO phase hooks.
- Uses SoC bounding box fields such as `num_dcc_mcaches` and power-management latencies.

## Integration Points

- Called by `dml2_top_interfaces.c` for DCN4-family project initialization.
- Drives PMO callbacks selected by `dml2_pmo_factory.c` and consumes core/DPMM/MCG callbacks selected by their factories.
- Produces `struct dml2_display_cfg_programming` for external wrappers and later DC resource programming.
- MCache programming output feeds HUBP pipe register setup through `dml2_build_mcache_programming_in_out`.

## Risks

- The optimization pipeline is stateful and order-sensitive; MCache must run before p-state because SubVP checks account for MCache usage, and final DPMM/core programming assumes the optimized display config is current.
- MCache validation has tight viewport/slice assumptions and mutates allocation offsets when a valid shift is found.
- Failure reporting is mixed between boolean returns and informative flags; callers must inspect both final result and `programming->informative`.
- Initialization does not propagate the PMO initialize return value in the final assignment path; component init errors before that are tracked through `result`.
- Fixed-size arrays use `DML2_MAX_PLANES` and `DML2_MAX_DCN_PIPES`; larger configurations require coordinated changes.

## Test/Build Signals

- Build signal: SOC15 top compiles only when all component factories and shared type definitions are present.
- Initialization signal: supported project IDs create MCG, DPMM, core, PMO, build min clocks, and populate `dml->funcs`.
- Mode-support signal: MCache calculation, global ID assignment, and admissibility all pass before `is_supported` becomes true.
- Programming signal: final output should have DPM, core programming, watermarks, MCache registers, and informative fields populated consistently.
- Failure signals include `failed_mcache_validation`, `failed_dpmm`, `failed_mode_programming`, and false returns from phase loops.
