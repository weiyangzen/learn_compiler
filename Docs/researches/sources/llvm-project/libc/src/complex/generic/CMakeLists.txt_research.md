# Research: sources/llvm-project/libc/src/complex/generic/CMakeLists.txt

## Purpose
Registers generic complex-number entrypoint objects.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks map each complex function to its source, public header, and support dependencies such as `complex_basic_ops`, `complex_type`, and type-property macros for f16/f128 variants.

## Control Flow
CMake evaluates one block per entrypoint; there is no runtime control flow.

## Dependencies
- CMake entrypoints: `cproj`, `cprojf`, `cprojl`, `cprojf16`, `cprojf128`, `conj`, `conjf`, `conjl`, `conjf16`, `conjf128`, `creal`, `crealf`, `creall`, `crealf16`, `crealf128`, `cimag`; plus 4 more.

## Integration Points
The parent complex CMake file aliases these generic targets into the public complex target namespace when available.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
