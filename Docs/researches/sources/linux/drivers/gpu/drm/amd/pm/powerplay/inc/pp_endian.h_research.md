# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/pp_endian.h

## Purpose

`pp_endian.h` centralizes endian conversion macros for values exchanged between the host driver and the SMC. It documents that the SMC-facing representation for 16-bit and 32-bit values is big-endian.

## Important APIs/data structures

- `PP_HOST_TO_SMC_UL(X)` converts a 32-bit host value to big-endian.
- `PP_SMC_TO_HOST_UL(X)` converts a 32-bit big-endian SMC value to CPU endian.
- `PP_HOST_TO_SMC_US(X)` converts a 16-bit host value to big-endian.
- `PP_SMC_TO_HOST_US(X)` converts a 16-bit big-endian SMC value to CPU endian.
- `CONVERT_FROM_HOST_TO_SMC_UL(X)`, `CONVERT_FROM_SMC_TO_HOST_UL(X)`, and `CONVERT_FROM_HOST_TO_SMC_US(X)` mutate the lvalue in place.

## Control flow

There is no runtime flow beyond macro expansion. Callers either wrap expressions for converted values or pass lvalues into the in-place `CONVERT_*` macros before writing tables to the SMC or after reading tables back.

## Dependencies

The macros depend on kernel endian helpers `cpu_to_be32`, `be32_to_cpu`, `cpu_to_be16`, and `be16_to_cpu`, which must be available through the including context.

## Integration points

SMU/SMC table upload and download paths use these conversions when firmware ABI fields are big-endian. The header is a small bridge between host-native PPTable/driver structures and SMC-visible binary layouts.

## Risks

The in-place macros evaluate and assign their argument, so callers must pass a real lvalue with the expected width. There is no `CONVERT_FROM_SMC_TO_HOST_US` macro even though a non-mutating `PP_SMC_TO_HOST_US` exists; consumers needing in-place 16-bit conversion must handle that explicitly. Applying conversion twice corrupts values, so ownership of host-endian versus SMC-endian state must be clear.

## Test/build signals

Build signals require endian helper declarations in the include chain. Functional signals come from SMC table round trips: values written on little-endian hosts should match firmware expectations, and values read back should decode consistently across host architectures.
