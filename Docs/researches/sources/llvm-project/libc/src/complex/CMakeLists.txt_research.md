# Research: sources/llvm-project/libc/src/complex/CMakeLists.txt

## Purpose
Connects public complex entrypoints to generic implementations.

## Important APIs/Data Structures
- `add_complex_entrypoint_object` computes the generic target name and creates an alias entrypoint when that target exists.

## Control Flow
CMake adds the `generic` subdirectory, defines the helper function, then invokes it for real, imaginary, conjugate, and projection variants across supported floating types.

## Dependencies
- Subdirectories: `generic`.

## Integration Points
This is the integration layer between `src/complex` public names and `src/complex/generic` implementation objects.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
