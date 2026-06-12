# Research: sources/llvm-project/libc/test/src/__support/fixed_point/CMakeLists.txt

## Purpose
This CMake file registers fixed-point support tests when the compiler supports fixed-point types.

## Important APIs/Data Structures
It checks `LIBC_COMPILER_HAS_FIXED_POINT`, creates `libc-fixed-point-tests`, and adds `fx_bits_test` with dependencies on `fixed_point.fx_bits` and integer literals.

## Control Flow
The file returns immediately when fixed-point support is unavailable. Otherwise it creates the custom test target and registers `fx_bits_test`.

## Dependencies
It depends on CMake feature detection for fixed-point support and the libc fixed-point support targets.

## Integration Points
This file gates fixed-point tests so unsupported compilers do not fail parsing fixed-point syntax.

## Risks
Coverage is absent on compilers without fixed-point support. A misdetected feature flag could either skip valid coverage or try to compile unsupported syntax.

## Test/Build Signals
When fixed-point support is enabled, configuration should include `libc-fixed-point-tests` and `fx_bits_test`.
