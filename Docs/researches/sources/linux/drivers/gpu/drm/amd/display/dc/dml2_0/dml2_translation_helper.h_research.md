# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_translation_helper.h

## Purpose
This header exposes the DML2.0 translation boundary between DC state/resource structures and DML core structures.

## Important APIs and data structures
- Initialization APIs: `dml2_init_ip_params()`, `dml2_init_socbb_params()`, and `dml2_init_soc_states()`.
- Legacy translation APIs: `dml2_translate_ip_params()`, `dml2_translate_socbb_params()`, and `dml2_translate_soc_states()`.
- Display-state adapter: `map_dc_state_into_dml_display_cfg()`.
- Register-copy adapter: `dml2_update_pipe_ctx_dchub_regs()`.
- `is_dp2p0_output_encoder()` is declared here, although its implementation is in `dml2_utils.c`.

## Control flow
The header only declares functions. Callers choose native initialization or legacy translation based on `dml2_configuration_options.use_native_soc_bb_construction`, then use display mapping before DML mode support.

## Dependencies
It relies on forward-visible DC and DML types supplied by included or prior headers in its users, including `struct dml2_context`, `struct dc`, `struct dc_state`, `struct dml_display_cfg_st`, `struct pipe_ctx`, and DML register structs.

## Integration points
The wrapper initialization path calls the IP/SOC/state functions. The mode-support path calls `map_dc_state_into_dml_display_cfg()`. The RQ/DLG utility path calls `dml2_update_pipe_ctx_dchub_regs()` after extracting register data from DML.

## Risks
Because this header does not include all defining headers itself, include order matters in translation units that use these prototypes. The `is_dp2p0_output_encoder()` declaration placement can also obscure that the implementation lives in utilities.

## Test/build signals
Compile success across wrapper, translation, and utility units is the primary signal. Runtime signals are correct DML display configuration population and valid DCHUB register propagation.
