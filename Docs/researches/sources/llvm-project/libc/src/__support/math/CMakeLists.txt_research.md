# Research: sources/llvm-project/libc/src/__support/math/CMakeLists.txt

## Purpose
This CMake file declares LLVM libc `add_header_library` targets for math support headers. For this subset it wires inverse trigonometric and inverse hyperbolic implementation headers into the libc build graph: `acos`, `acosf`, `acosf16`, `acosh_float_constants`, `acoshf_utils`, `acoshf`, `acoshf16`, `acospif`, `acospif16`, `asin_utils`, `asin`, `asinhf`, `asinhf16`, `asinpi`, `asinpif`, `asinbf16`, `asinf`, `asinf16`, `asinpif16`, and `atan`.

## Important APIs/Data Structures
The important API is CMake's local `add_header_library` macro. Each block names a logical target, lists public `HDRS`, and lists direct `DEPENDS`. Dependencies are expressed as local math targets such as `.asin_utils`, `.acoshf_utils`, `.inv_trigf_utils`, and `.atan_utils`, plus FPUtil support targets such as `fp_bits`, `fenv_impl`, `multiply_add`, `polyeval`, `sqrt`, `double_double`, `dyadic_float`, `except_value_utils`, and `cast`.

## Control Flow
CMake processes the file top to bottom and registers independent header libraries. The listed targets are mostly single-header targets. Utility targets such as `asin_utils`, `acosh_float_constants`, and `acoshf_utils` are declared before users that depend on them, while some users depend on support targets outside this work item, especially `.inv_trigf_utils` and `.atan_utils`.

## Dependencies
Double-precision `asin`, `acos`, and `asinpi` depend on `.asin_utils`, double-double arithmetic, dyadic Float128 support, FP environment handling, and CPU feature macros. Float and half variants depend on FP bit manipulation, casts, polynomial evaluation, fused multiply-add helpers, square root helpers, and exception-value tables where they preserve exact rounding cases. Hyperbolic float variants share `.acoshf_utils`, which itself depends on `.acosh_float_constants`.

## Integration Points
The declared targets are consumed by libc math function wrappers and tests that include these headers through the build target graph. The file is also the integration contract that lets optional type support, such as `float16`, bring in the right macro and FPUtil dependencies.

## Risks
Missing a dependency can produce include or link-order failures in modular builds even if a direct include works in a monolithic build. Overdeclaring dependencies can hide missing direct includes. The target names also encode precision-specific contracts; mixing `.asin_utils` and `.inv_trigf_utils` would affect correctness and build layering.

## Test/Build Signals
Useful signals are successful CMake configure, successful construction of each `libc.src.__support.math.*` header target, and libc math tests that instantiate the corresponding public functions. Header-only changes should still be validated in configurations with and without accurate-pass macros and with optional `float16` support enabled.
