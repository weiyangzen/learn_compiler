# Research: sources/gcc/libgfortran/m4/parity.m4

## Purpose
- Generates implementations of the logical `PARITY` intrinsic, which reduces a logical array by repeated inequality.

## Important APIs/Data Structures
- Includes `ifunction.m4` and expands a single `ARRAY_FUNCTION`.
- Uses a logical scalar accumulator `result`, initialized to false.
- Emission is guarded by `HAVE_<atype>` and `HAVE_<rtype>` feature macros.

## Control Flow
- Each reduced section starts with `result = 0`.
- Every source element updates the accumulator as `result = result != *src`, implementing logical XOR parity.
- The shared section-reduction framework handles descriptor allocation, sectioning, and optional `DIM` behavior.

## Dependencies
- Depends on `iparm.m4`, `ifunction.m4`, and libgfortran descriptor/runtime helpers.
- Unlike `iparity.m4`, this file operates on logical rather than integer data.

## Integration Points
- Generates the libgfortran runtime support for the `PARITY` intrinsic.
- Reuses the same reduction infrastructure as `SUM` and `PRODUCT` with a logical-specific inner update.

## Risks
- Because the reduction body is very small, most behavior risk lies in the shared template and type inference rather than local logic.
- Logical representation must align with the generic template’s typed source access.

## Test/Build Signals
- Odd/even counts of true values across full-array and sectioned reductions are the core semantic tests.
- Build success depends on the logical type variants being enabled by configuration macros.
