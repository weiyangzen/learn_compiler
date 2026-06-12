# Research: sources/llvm-project/libc/src/link/CMakeLists.txt

## Purpose
Registers link-editor/runtime introspection entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` defines `dl_iterate_phdr` with public link header and loader support dependencies.

## Control Flow
CMake declares the entrypoint object; no runtime control flow is present.

## Dependencies
- CMake entrypoints: `dl_iterate_phdr`.

## Integration Points
This connects the public link API to dynamic loader program-header iteration support.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
