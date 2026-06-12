# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.h

## Purpose
This header exposes the FPU-side initialization functions used by the non-FPU DML2 wrapper to build IP, SOC bounding-box, and SOC state data.

## Important APIs and data structures
- `initialize_dml2_ip_params()` selects native or legacy IP parameter population.
- `initialize_dml2_soc_bbox()` selects native or legacy SoC bounding-box population.
- `initialize_dml2_soc_states()` selects native or legacy SoC state-table population.
- The signatures use `struct dml2_context`, `struct dc`, `struct ip_params_st`, `struct soc_bounding_box_st`, and `struct soc_states_st`.

## Control flow
The header itself has no executable flow. Implementations decide between native DML2 construction and legacy translation using `dml2->config.use_native_soc_bb_construction`.

## Dependencies
It includes `os_types.h` and forward-declares the required structures. Implementations depend on DML2 translation helpers and the DC object.

## Integration points
`dml2_wrapper.c` calls these functions during `dml2_init()`. They form the bridge from context lifecycle to the FPU implementation that can perform floating-point DML setup.

## Risks
Because this header intentionally keeps declarations minimal, including code must already have the concrete DML/DC type definitions where needed. Incorrect use outside the FPU-safe wrapper path could violate kernel floating-point restrictions.

## Test/build signals
Compile success validates lifecycle-to-FPU linkage. Runtime signals are correct IP/SOC/state initialization for both native construction and legacy translation modes.
