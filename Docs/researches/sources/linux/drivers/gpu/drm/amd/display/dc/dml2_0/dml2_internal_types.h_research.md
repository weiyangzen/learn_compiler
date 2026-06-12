# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_internal_types.h

## Purpose

This header defines top-level internal wrapper state for DML2.0 and DML2.1 integration with Display Core. It bridges legacy DML display-mode core structs, policy scratch, pipe mapping, and the newer DML2.1 top API state under one `struct dml2_context`.

## Important APIs/Data Structures

- `struct dml2_wrapper_optimize_configuration_params` groups inputs for wrapper-level configuration optimization.
- `struct dml2_dml_to_dc_pipe_mapping` records mappings between DML display-config indices, DML pipe indices, DC stream ids, DC plane ids, and plane indices.
- `struct dml2_wrapper_scratch` holds DML2.0 working display configs, policies, mode-support params, dummy p-state table, pipe mapping, flags, and HPO encoder mapping.
- `enum dml2_architecture` distinguishes DML2.0 and DML2.1 paths.
- `struct dml21_wrapper_scratch` stores MCache preparation locals and a temporary pipe for DML2.1.
- `struct dml2_pipe_combine_factor` and `struct dml2_pipe_combine_scratch` track source and target ODM/MPC factors for pipe remapping.
- `struct dml2_context` is the main integration context containing configuration, helper scratch, pipe-combine scratch, and architecture-specific unions for v20 or v21 state.

## Control Flow

The header has no executable control flow. Its layout determines which fields resource management and wrappers use depending on `ctx->architecture`. DML2.0 uses the `v20` mode-lib context and wrapper scratch; DML2.1 uses `v21` initialization, display config, mode support, mode programming, and pipe mapping structs.

## Dependencies

It includes `dml2_dc_types.h`, `display_mode_core.h`, `dml2_wrapper.h`, `dml2_policy.h`, `dml_top.h`, and `dml21_wrapper.h`. These provide DC types, legacy DML core structures, wrapper configuration options, policy structs, public DML2.1 top API structs, and DML2.1 wrapper definitions.

## Integration Points

`dml2_dc_resource_mgmt.c` consumes `struct dml2_context`, pipe mapping, architecture, callbacks, and pipe-combine scratch. Wrapper code uses the v20 and v21 unions to run the appropriate DML generation and mode-programming flow. The context also stores configuration callbacks that resource management invokes to update DC pipe topology.

## Risks

The v20/v21 union requires callers to respect `architecture`; reading the wrong branch corrupts interpretation of memory. Fixed maximums such as `__DML2_WRAPPER_MAX_STREAMS_PLANES__` must match supported display counts. Pipe mapping validity arrays must be maintained with the ID arrays or lookups can assert and return sentinel indices. This context aggregates large scratch structs, so stack versus heap allocation decisions matter.

## Test/Build Signals

Builds should cover both DML2.0 and DML2.1 architectures. Tests should populate mappings for multiple streams and planes, run pipe mapping through `dml2_dc_resource_mgmt.c`, verify wrapper scratch isolation between architectures, and check instance sizing/allocation for the DML2.1 top structs embedded in `v21`.
