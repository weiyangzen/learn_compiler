# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/CMakeLists.txt

## Purpose
Adds a specialized clang-doc lit target so clang-doc tests can be built and run without all extra-tool tests.

## Important APIs/Data Structures
Uses `add_lit_testsuite` for `check-clang-extra-clang-doc` and conditionally `add_dependencies` for `ClangDocBenchmark`.

## Control Flow
Registers the clang-doc test tree with the current binary directory, excludes it from check-all, and depends on the `clang-doc` executable plus LLVM utility deps.

## Dependencies
Depends on `clang-doc`, `${LLVM_UTILS_DEPS}`, and optional benchmark target when benchmarks are enabled.

## Integration Points
Complements the parent test CMake file, which skips clang-doc in broad test suite discovery and enters this subdirectory separately.

## Risks
If utility dependencies are incomplete, tests using FileCheck or split-file fail at runtime. Benchmark dependency is conditional and must track target naming.

## Test/Build Signals
`check-clang-extra-clang-doc` is the build/test signal for this subset.
