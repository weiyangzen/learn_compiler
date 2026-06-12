# Research: sources/llvm-project/flang/lib/CMakeLists.txt

## Purpose
Defines the top-level library subdirectory layout for Flang's `lib` tree in CMake.

## Important APIs/Data Structures
The file calls `add_subdirectory` for `Evaluate`, `Decimal`, `Lower`, `Parser`, `Semantics`, `Support`, `Frontend`, `FrontendTool`, `Utils`, and `Optimizer`. It conditionally adds `Testing` when `FLANG_INCLUDE_TESTS` is true.

## Control Flow
CMake processes subdirectories in listed order. The only branch is the `if (FLANG_INCLUDE_TESTS)` guard around testing library inclusion.

## Dependencies
Depends on each named subdirectory having its own CMake configuration. The ordering can matter for target definitions and dependencies.

## Integration Points
This is the build-system entry for Flang libraries. It connects the library components researched in this group to the larger LLVM CMake build.

## Risks
Adding/removing/reordering subdirectories can affect target visibility or dependency availability. Testing libraries are excluded unless the build option is enabled.

## Test/Build Signals
Primary signal is successful CMake configure and build of Flang libraries. Builds with `FLANG_INCLUDE_TESTS=ON` should include the `Testing` subdirectory; builds without it should skip those targets.
