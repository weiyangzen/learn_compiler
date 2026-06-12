# Research: sources/llvm-project/libc/src/compiler/CMakeLists.txt

## Purpose
Selects compiler runtime support entrypoints.

## Important APIs/Data Structures
- `add_subdirectory` and entrypoint aliasing connect compiler support declarations to generic implementations.

## Control Flow
Configuration-time flow wires the generic implementation into the public compiler support target namespace.

## Dependencies
- CMake entrypoints: `__stack_chk_fail`.
- Subdirectories: `${CMAKE_CURRENT_SOURCE_DIR}/${LIBC_TARGET_OS}`, `generic`.

## Integration Points
This integrates stack-protector failure support with libc build targets.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
