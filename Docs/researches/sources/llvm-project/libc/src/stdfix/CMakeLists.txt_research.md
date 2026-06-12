# Research: sources/llvm-project/libc/src/stdfix/CMakeLists.txt

## Purpose
Defines the stdfix entrypoint build matrix for LLVM libc fixed-point operations when the compiler supports fixed-point types.

## Important APIs/Data Structures
Registers abs, sqrt, round, <suffix>bits, bits<suffix>, countls, idiv, rdivi, uhksqrtus, uksqrtui, exphk, and expk entrypoint objects.

## Control Flow
The file first returns early when LIBC_COMPILER_HAS_FIXED_POINT is false. Otherwise it iterates suffix groups to create many thin wrapper targets, with specialized entries for integer-square-root and fixed-point exponential helpers.

## Dependencies
Depends primarily on libc.src.__support.fixed_point.fx_bits, fixed_point.sqrt, fixed_point.fx_rep, cpp::bit, and stdfix macro/type headers.

## Integration Points
This build matrix connects C fixed-point extension APIs to shared fixed_point support implementations.

## Risks
The whole directory is feature-gated by compiler fixed-point support; suffix coverage and type-specific dependency correctness are the main maintenance risks.

## Test/Build Signals
Build signals are the compiler feature gate and successful generation of all add_entrypoint_object targets. Numeric tests should focus on saturation, rounding, representation casts, division, sqrt, and exp ranges.
