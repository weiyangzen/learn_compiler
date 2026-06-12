# Research: sources/llvm-project/clang-tools-extra/clang-doc/support/CMakeLists.txt

## Purpose
Builds the lightweight `clangDocSupport` static library for clang-doc support utilities that avoid direct conceptual dependence on clang-doc core logic.

## Important APIs/Data Structures
The CMake target includes `File.cpp` and `Utils.cpp`, requests LLVM `Support`, and declares `clangDocSupport` as a static clang library.

## Control Flow
CMake collects the support source files into a single static library. The clang-doc tool links this target for path, file copy, and asset discovery helpers.

## Dependencies
Depends on LLVM Support and the clang CMake helper function `add_clang_library`. The source files themselves use LLVM path and filesystem APIs.

## Integration Points
`tool/CMakeLists.txt` links `clangDocSupport` into the `clang-doc` executable. Support APIs are included by `ClangDocMain.cpp` and generator resource handling.

## Risks
The comment says the library does not depend on clang conceptually, but `Utils.h` includes `Representation.h`, so dependency boundaries are not completely pure. If support grows, this target can become an accidental coupling point.

## Test/Build Signals
Build success of `clangDocSupport` and downstream `clang-doc` is the main signal. Tests should cover path appending, relative path computation, file copying, and default asset registration.
