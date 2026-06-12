# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/invalid-options.cpp

## Purpose
Tests clang-doc error and warning paths for invalid output directories, bad formats, missing assets, mapping failures, and invalid executors.

## Important APIs/Data Structures
Uses C++ declarations plus lit `RUN:` commands and FileCheck prefixes (ASSET-WARN, BAD-FORMAT, EXECUTOR-FAIL, MAP-FAIL, MAP-WARN, OUTPUT-FAIL, OUTPUT-FAIL-SAME, RUN) to validate generated clang-doc output.

## Control Flow
The test creates a temporary output directory, invokes clang-doc in one or more formats, then FileCheck reads generated JSON/HTML/Markdown artifacts. It has 8 lit command line(s).

## Dependencies
Depends on the `clang-doc` executable, lit substitutions, FileCheck, and any adjacent `Inputs` fixtures named by `%S` paths.

## Integration Points
Runs under the clang-doc lit suite configured by `test/clang-doc/CMakeLists.txt` and validates mapper, reducer, and generator behavior.

## Risks
Output checks are intentionally structural and order-sensitive. Changes in USR generation, mangling, formatting, or template constraint spelling can require coordinated test updates.

## Test/Build Signals
Pass signal is successful clang-doc execution and FileCheck matches for all generated artifacts; negative tests expect `not clang-doc` failures.
