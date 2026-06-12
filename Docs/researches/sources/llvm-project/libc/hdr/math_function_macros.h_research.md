# Research: sources/llvm-project/libc/hdr/math_function_macros.h

## Purpose
This header proxies the `math_function_macros` macro surface between llvm-libc full-build headers and the platform overlay header path.

## Important APIs/Data Structures
Public surface is preprocessor macro availability rather than functions. Guard/macro names found here include `LLVM_LIBC_HDR_MATH_FUNCTION_MACROS_H`, `_GLIBCXX_INCLUDE_NEXT_C_HEADERS`.

## Control Flow
In `LIBC_FULL_BUILD`, the header includes llvm-libc generated macro definitions. In overlay mode, it includes the corresponding platform header or overlay helper, then supplies compatibility definitions when the host header lacks newer constants.

## Dependencies
Direct includes are `include/llvm-libc-macros/math-function-macros.h`, `math.h`. Compatibility constants observed in the file include none declared directly.

## Integration Points
Generated public headers and implementation code include these proxy headers to get a stable macro namespace across full-build and overlay configurations.

## Risks
The proxy must avoid redefining host macros inconsistently while still filling gaps on older systems. Any mismatch between generated macro bundles and overlay headers can change public ABI or feature-test behavior.

## Test/Build Signals
Build signals are successful preprocessing in both full-build and overlay configurations. Targeted compile tests should verify that expected constants are visible and have ABI-compatible values.
