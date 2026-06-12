# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.c

## Purpose
This file implements the FPU-side DML2.0 validation engine: bounding-box initialization dispatch, DML mode support calls, policy optimization, DML mode programming, DC resource mapping, DET recalculation, clock/watermark extraction, and copy helpers.

## Important APIs and data structures
- Initialization wrappers: `initialize_dml2_ip_params()`, `initialize_dml2_soc_bbox()`, and `initialize_dml2_soc_states()`.
- Validation APIs: `dml2_validate_and_build_resource()` and `dml2_validate_only()`.
- Debug/output APIs: `dml2_apply_debug_options()`, `dml2_extract_dram_and_fclk_change_support()`, and `dml2_prepare_mcache_programming()`.
- Copy APIs: `dml2_copy()` and `dml2_create_copy()`.
- Internal flow relies on `struct dml2_wrapper_scratch`, `struct dml_display_cfg_st`, `struct dml_mode_support_info_st`, DML policy structs, dummy pstate tables, and DML-to-DC mapping scratch.

## Control flow
Full validation clears scratch/policy/mode state, initializes DET scratch, copies dummy pstate data, and calls `call_dml_mode_support_and_programming()`. That function may compute a temporary G6 read state, runs `dml_mode_support_wrapper()`, selects the minimum state, and calls `dml_mode_programming()`. The mode-support wrapper builds scaling params, maps DC state into DML config, applies DET policy, calls `dml_mode_support_ex()`, applies software policy checks, tries ODM-based clock optimization, and maps hardware resources into scratch mapping.

If DML succeeds, full validation maps DC pipes, verifies DET allocation and optionally reruns mode support/programming once, then writes output clocks, DPPCLK/RQ/DLG data, watermarks, writeback watermarks, and z-state-related values into `dc_state`. Validate-only follows a shorter path: clear scratch, build policy, map state, optionally apply DET policy, call mode support, and enforce software policy.

## Dependencies
The file includes DML core, DML2 internal types, utilities, policy, translation, MALL phantom, DC resource management, DML2 wrapper headers, and DML2.1 wrapper headers. It calls DML core functions such as `dml_mode_support_ex()` and `dml_mode_programming()`, plus DC-specific callbacks for scaling and resource mapping.

## Integration points
`dml2_wrapper.c` dispatches validation into this file for DML2.0 contexts. `dml2_utils.c`, `dml2_translation_helper.c`, `dml2_policy.c`, and `dml2_dc_resource_mgmt` provide the lower-level mapping and programming helpers. DML2.1 contexts are delegated to DML2.1 copy and mcache helpers.

## Risks
- The full path mutates `dc_state` while validating, so callers must not share a state across concurrent validation.
- The temporary G6 read path asserts on missing state but has a fallback for `-1`; this is sensitive to FRL and pstate table behavior.
- Optimization loops depend on policy rollback correctness when an optimized config fails.
- DET verification assumes one recalculation pass is sufficient and asserts otherwise.

## Test/build signals
Build coverage requires floating-point display code. Runtime signals include passing validate-only and full-validation modes, stable pipe mapping after DML, correct low-state selection, no DET second-pass assertion, populated watermarks, and correct clocks in `context->bw_ctx.bw.dcn.clk`.
