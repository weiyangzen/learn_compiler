# Research: sources/llvm-project/libc/src/locale/CMakeLists.txt

## Purpose
Registers locale management entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks cover locale object creation/destruction, current locale selection, `localeconv`, and `setlocale`, with dependencies on locale types and support helpers.

## Control Flow
CMake creates one entrypoint object per locale API.

## Dependencies
- CMake entrypoints: `localeconv`, `newlocale`, `duplocale`, `setlocale`, `uselocale`, `freelocale`.

## Integration Points
This file integrates locale wrappers with public locale headers and internal locale support.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
