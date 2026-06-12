# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.h

## Purpose
This header defines the public DML2 wrapper interface and the configuration/callback structures that bind DML to AMD DC resource management.

## Important APIs and data structures
- `struct dml2_soc_mall_info` describes MALL cache/block geometry and allocation limits.
- `struct dml2_dcn_clocks` carries DML clock and pstate outputs back to DC.
- `struct dml2_dc_callbacks` and `struct dml2_dc_svp_callbacks` inject DC resource, scaling, pipe, phantom, MALL, and stream lookup operations into DML2.
- `struct dml2_clks_limit_table`, `struct dml2_soc_bbox_overrides`, and `struct dml2_configuration_options` configure bounding-box overrides, pstate forcing, resource mapping, VM settings, and DML2 behavior.
- Public APIs include lifecycle, copy, validate, debug, clock-change extraction, mcache preparation, validate-only, validate-and-build-resource, and memory allocation functions.

## Control flow
The header documents the expected validation split: validate-only checks mode support without building hardware resources, while validate-and-build-resource runs mode support, optimization, programming, and resource mapping. Actual control flow is implemented in `dml2_wrapper.c` and `dml2_wrapper_fpu.c`.

## Dependencies
It includes `os_types.h` and forward-declares DC/DML structures to keep this API lightweight. Callback fields depend on resource-pool, stream, plane, pipe, DSC, mcache, and SubVP types defined elsewhere in the display stack.

## Integration points
This is the central interface consumed by DC state lifecycle and validation code. Configuration callbacks connect DML2 to DC resource allocation, scaling params, HPO/ODM/MPC slice management, SubVP phantom-resource management, and MALL allocation.

## Risks
- The callback table is large and mostly required by convention; missing callbacks can fail deep inside validation.
- Configuration options alter validation semantics substantially, especially `skip_hw_state_mapping`, `use_native_soc_bb_construction`, `minimize_dispclk_using_odm`, and SubVP force flags.
- `DML2_MAX_NUM_DPM_LVL` bounds local clock tables and must match producer expectations.

## Test/build signals
Compile success validates API consumers. Runtime signals include successful DML2 create/validate/destroy cycles, correct callback invocation, stable clock output in `dc_state`, and correct DML2.1 fallback behavior where enabled.
