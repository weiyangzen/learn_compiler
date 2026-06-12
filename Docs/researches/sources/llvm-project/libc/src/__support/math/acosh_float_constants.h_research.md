# Research: sources/llvm-project/libc/src/__support/math/acosh_float_constants.h

## Purpose
`acosh_float_constants.h` provides shared lookup tables for float-oriented logarithm range reduction used by `acoshf_utils.h`. These constants support `acoshf`, `asinhf`, and half-precision hyperbolic variants that reuse the same `log_eval` helper.

## Important APIs/Data Structures
The file defines three inline constexpr arrays in `acoshf_internal`: `R_LOG[64]`, `C_LOG[64]`, and `LOG_R[64]`. `R_LOG` stores reciprocal-like reduction constants, `C_LOG` stores compensation terms used when FMA is unavailable, and `LOG_R` stores logarithms of the reduction constants.

## Control Flow
There is no executable control flow. Consumers index these arrays during logarithm range reduction. `R_LOG` and `LOG_R` use the same 6-bit index derived from a normalized mantissa; `C_LOG` is conditionally used to preserve exact range reduction on targets without double FMA.

## Dependencies
The header includes attributes/config macro support. Its functional dependency is the indexing contract in `acoshf_utils.h`, not a runtime call dependency.

## Integration Points
The CMake target is `acosh_float_constants`, and `acoshf_utils` depends on it. Through `acoshf_utils`, the constants affect `acoshf`, `acoshf16`, `asinhf`, and `asinhf16`.

## Risks
All table entries are precision-critical. A changed index calculation in `log_eval` must stay synchronized with the table layout. FMA and non-FMA paths have different exactness assumptions, so `C_LOG` cannot be treated as dead data even if an FMA build does not use it.

## Test/Build Signals
Signals include successful builds of `acoshf_utils` on FMA and non-FMA configurations, accuracy tests for `log_eval` consumers, and targeted values near mantissa bucket boundaries where table indexing changes.
