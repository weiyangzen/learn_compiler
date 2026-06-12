# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.h

## Purpose

This header declares the DCN4/DCN42 DML2.1 core entry points implemented by `dml2_core_dcn4.c`. It is the narrow interface used by higher-level DML orchestration to initialize a DCN4-family core, evaluate mode support, build programming, populate informative diagnostics, and calculate MCache allocation.

## Important APIs/data structures

- `core_dcn4_initialize(struct dml2_core_initialize_in_out *in_out)` initializes a DCN4 core instance.
- `core_dcn42_initialize(struct dml2_core_initialize_in_out *in_out)` initializes a DCN42 core instance using DCN42 base capabilities.
- `core_dcn4_mode_support(struct dml2_core_mode_support_in_out *in_out)` evaluates whether a display configuration is supported and fills support results.
- `core_dcn4_mode_programming(struct dml2_core_mode_programming_in_out *in_out)` builds programming output for a supported or selected configuration.
- `core_dcn4_populate_informative(struct dml2_core_populate_informative_in_out *in_out)` fills diagnostic/informative fields after support or programming calculations.
- `core_dcn4_calculate_mcache_allocation(struct dml2_calculate_mcache_allocation_in_out *in_out)` calculates per-plane MCache allocation.

The concrete in/out structures are forward-visible through internal shared headers before this header is included by implementation or dispatch code; this header itself does not include them.

## Control flow

There is no executable control flow here. The declarations define a call sequence used by the core dispatch layer: initialize first, run mode support, run mode programming, populate informative data, and optionally request MCache allocation. Both DCN4 and DCN42 initialization functions feed the same mode support/programming/populate/MCache entry points after generation-specific setup.

## Dependencies

The declarations depend on prior visibility of the `bool` type and the opaque in/out struct names. In the implementation, this is satisfied because `dml2_core_dcn4.c` includes internal shared type headers before including this header. Any new includer must follow the same include ordering or this header would need explicit includes.

## Integration points

- `dml2_core_dcn4.c` implements all declarations.
- Higher-level top or core dispatch code can install these functions as DCN4-family callbacks in a `dml2_core_instance`.
- The functions bridge top-level display/SoC/IP data structures from the public headers into DCN4 calculation helpers and programming outputs.

## Risks

- The header has no include guard dependencies beyond its own guard, but it relies on external type declarations and `bool`. Standalone inclusion can fail.
- The DCN42 path only differs at initialization; all later calls use `core_dcn4_*` functions. Generation-specific behavioral differences must therefore be captured in initialized capability tables or calculation helpers.
- Function signatures use mutable in/out structs, so callers must understand which fields are inputs, outputs, and scratch-sensitive.

## Test/build signals

- Build signal: dispatch code including this header should compile when internal shared type declarations are included first.
- Link signal: all six declared functions must resolve to `dml2_core_dcn4.c`.
- Behavioral signal: DCN4 and DCN42 instances should diverge according to their initialized caps while sharing the same support and programming entry points.
