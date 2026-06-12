# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.h

## Purpose
This header defines the core `display_mode_lib` object and function dispatch table for the legacy Display Mode Library. It is the central contract between DCN-specific bounding-box setup, DML validation/recalculation, and request/DLG register generation.

## Important APIs/data structures
`enum dml_project` identifies supported DML project variants: Navi10/DCN20, DCN201, Navi10v2, DCN21, DCN30, DCN31, DCN314, DCN315, and DCN32. `struct dml_funcs` stores function pointers for register generation, validation, and recalculation. It contains both older RQ/DLG signatures and DCN32-style v2 signatures.

`struct display_mode_lib` stores `ip`, `soc`, project, `vba` state, logger pointer, function table, a six-entry `dml_pipe_state` array, and `validate_max_state`. Public functions are `dml_init_instance`, `dml_get_status_message`, `dml_log_pipe_params`, and `dml_log_mode_support_params`.

## Control flow
The header itself has no executable flow, but it defines the dispatch model: callers initialize a `display_mode_lib` with SoC/IP/project data, then call `lib->funcs.validate`, `lib->funcs.recalculate`, or the applicable RQ/DLG callbacks.

## Dependencies
It includes `dm_services.h`, `dc_features.h`, `display_mode_structs.h`, `display_mode_enums.h`, and `display_mode_vba.h`. Those headers provide logging/services, maximum dimensions, the SoC/IP/pipe data contract, enum domains, and VBA internal state.

## Integration points
DCN-specific FPU files call `dml_init_instance` to bind project callbacks. DML consumers use `display_mode_lib` as the mutable state container for validation results, pipe state, and register calculations. DCN32 request/DLG code is integrated through the v2 function pointer members.

## Risks
The six-entry `dml_pipe_state` array assumes a maximum pipe count compatible with the target configurations; mismatches with hardware constants would be dangerous. The struct contains a copied function table, so initialization must precede use and project selection must be correct. Consumers must know whether to call old or v2 callback members.

## Test/build signals
Build coverage checks function-pointer signatures against implementations. Runtime signals include successful `dml_init_instance` for every supported project, valid callback dispatch, and correct logging/validation behavior from populated `display_mode_lib` objects.
