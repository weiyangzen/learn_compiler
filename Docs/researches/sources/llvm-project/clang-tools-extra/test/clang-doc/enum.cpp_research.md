# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/enum.cpp

## Purpose
Driver test for enum documentation using the `Inputs/enum.cpp` fixture across html, md, md_mustache, and json outputs.

## Important APIs/Data Structures
Uses C++ declarations plus lit `RUN:` commands and FileCheck prefixes (HTML-ANIMAL, HTML-ANIMAL-LABEL, HTML-ANIMAL-NEXT, HTML-INDEX, HTML-INDEX-LABEL, HTML-INDEX-NEXT, HTML-PERM, HTML-PERM-LABEL) to validate generated clang-doc output.

## Control Flow
The test creates a temporary output directory, invokes clang-doc in one or more formats, then FileCheck reads generated JSON/HTML/Markdown artifacts. It has 17 lit command line(s).

## Dependencies
Depends on the `clang-doc` executable, lit substitutions, FileCheck, and any adjacent `Inputs` fixtures named by `%S` paths.

## Integration Points
Runs under the clang-doc lit suite configured by `test/clang-doc/CMakeLists.txt` and validates mapper, reducer, and generator behavior.

## Risks
Output checks are intentionally structural and order-sensitive. Changes in USR generation, mangling, formatting, or template constraint spelling can require coordinated test updates.

## Test/Build Signals
Pass signal is successful clang-doc execution and FileCheck matches for all generated artifacts; negative tests expect `not clang-doc` failures.
