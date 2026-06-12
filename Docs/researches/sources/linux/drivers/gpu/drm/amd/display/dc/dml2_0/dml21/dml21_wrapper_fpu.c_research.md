# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.c

## Purpose

`dml21_wrapper_fpu.c` implements the FPU-requiring DML 2.1 validation and programming path. It initializes DML21 configuration, maps DC state into DML inputs, invokes DML top-level mode support/programming APIs, maps resources back to DC state, copies clocks/watermarks/register programming, handles SubVP/FAMS2, and prepares mcache programming.

## Important APIs/Data Structures

- `dml21_init()` sets architecture, populates configuration options, fills DML init parameters, and calls `dml2_initialize_instance()`.
- `dml21_validate()` dispatches to support-only or full programming validation based on `enum dc_validate_mode`.
- `dml21_check_mode_support()` maps a `dc_state` to DML and calls `dml2_check_mode_supported()`.
- `dml21_mode_check_and_programming()` maps DC state, calls `dml2_build_mode_programming()`, maps HW resources, handles phantoms, programs pipes, copies clocks and watermarks, and builds FAMS2 programming.
- `dml21_prepare_mcache_programming()` builds per-plane/per-pipe mcache configuration descriptors and calls `dml2_build_mcache_programming()`.
- Static helpers populate force-pstate configuration, calculate RQ/DLG/HUBP outputs into DC state, and convert DML mcache allocation into `dc_mcache_params`.

## Control Flow

Initialization copies caller config, applies DC debug force-pstate overrides, populates DML init parameters through the translation helper, and initializes the DML instance.

Support-only validation clears display config, mapping, and mode-support scratch; handles empty contexts as supported; removes stale phantoms; maps DC state into DML display config; then calls `dml2_check_mode_supported()`.

Full programming validation clears display config, mapping, and programming scratch. Empty stream states get minimum clocks and FAMS2 programming. Non-empty states remove stale phantoms, map DC state, build DML programming, map DML resources to DC pipes, optionally allocate mcaches, program per-pipe registers, copy global clocks and watermarks, and build FAMS2 programming.

Mcache preparation later walks programmed planes, finds associated DC main/phantom pipes, builds mcache viewport descriptors, calls `dml2_build_mcache_programming()`, and copies resulting mcache registers into each main and phantom pipe.

## Dependencies

The file includes DML2 internal types, DML top-level API, DCN4 calcs, DML21 utils/translation helpers, DML2 DC resource management, and wrapper headers. It depends on `dml2_initialize_instance()`, `dml2_check_mode_supported()`, `dml2_build_mode_programming()`, `dml2_build_mcache_programming()`, `dml2_map_dc_pipes()`, DML21 translation helpers, DML21 utility helpers, and callback tables for phantom handling, mcache allocation, and resource pool functions.

It also depends on DC `dc_state`, `resource_context`, `pipe_ctx`, `bw_ctx`, watermark storage, clock fields, and debug/config options.

## Integration Points

This file is the main DML21 integration point for DC validation. It is called from wrapper lifecycle/validation code and produces DC-facing outputs: pipe HUBP registers, DPP clocks, DET sizes, unbounded request flags, global arbiter regs, compbuf size, MALL byte totals, watermarks, clock requirements, pstate support, FAMS2 programming, and mcache register programming.

It integrates with SubVP by removing stale phantoms before validation, creating new phantoms after DML programming, and programming phantom pipes with phantom register sets.

## Risks

The file assumes many callback pointers are valid. Missing callbacks for phantom handling, scaling/resource mapping, or mcache allocation can skip required behavior or fault depending on the path.

The code indexes `clk_table.*.clk_values_khz` with `num_clk_values` when more than one value exists; if `num_clk_values` is a count rather than a last index, that expression is off by one.

Several paths return `true` after earlier `result` checks, relying on early returns for failures. Future changes can accidentally ignore a failed intermediate result.

Mcache programming assumes DML programming and DC pipe mapping are current. Calling `dml21_prepare_mcache_programming()` before successful mode programming can copy stale or null descriptors.

Full programming mutates `dc_state` by removing/releasing phantoms and adding new phantom streams/planes. Callers must treat validation mode as stateful.

## Test/Build Signals

Build coverage should compile with DML2 top-level APIs and DC resource-management callbacks available. Runtime signals should include support-only validation for empty and non-empty states, programming validation that populates DC bandwidth context, SubVP phantom creation/removal, correct pipe register programming for main and phantom pipes, correct watermark and clock copyout, mcache allocation/programming for plane0 and plane1 surfaces, and FAMS2 enablement matching DML outputs.
