# Research: sources/llvm-project/libc/utils/MPCWrapper/MPCUtils.cpp

## Purpose
- Implements MPC-backed expected-result comparisons for libc complex math tests.

## Important APIs/Data Structures
- `MPCNumber` wraps `mpc_t` lifetime, precision, rounding, and conversion from libc complex inputs.
- `internal::get_mpc_result` dispatches operations such as exponential, logarithmic, trigonometric, inverse, and arithmetic complex functions.
- `compare_*` and `explain_*` helpers support matchers declared in `MPCUtils.h`.
- Local declarations: `class MPCNumber`

## Control Flow
- Inputs are converted into high-precision MPC values, the selected `Operation` is evaluated with a requested rounding mode, and results are compared against libc complex outputs with diagnostics on mismatch.

## Dependencies
- Includes: `"MPCUtils.h"`, `"hdr/stdint_proxy.h"`, `"src/__support/CPP/array.h"`, `"src/__support/CPP/stringstream.h"`, `"utils/MPCWrapper/mpc_inc.h"`, `"utils/MPFRWrapper/MPCommon.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- MPC and MPFR ABI/header availability controls whether these tests can build.
- Complex rounding and signed-zero/NaN propagation are high-risk comparison details.

## Test/Build Signals
- Source length: 342 lines.
