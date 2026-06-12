# Research: sources/llvm-project/flang/test/lib/lit.local.cfg

## Purpose
Adjusts lit behavior below `test/lib` so C++ files are treated as support sources rather than direct shell tests.

## Important APIs/Data Structures
Important data is `config.suffixes`, which deliberately excludes `.cpp` while preserving executable test suffixes used in lower directories.

## Control Flow
Lit loads this local config when discovering tests in `test/lib`; the suffix override changes discovery before tests are enumerated.

## Dependencies
Depends on the parent lit configuration object. It does not import external modules beyond lit's config environment.

## Integration Points
Integrated with test-only libraries such as alias-analysis and OpenACC interface passes, whose `.cpp` files are built by CMake and should not be run as lit scripts.

## Risks
Risk is accidental test discovery if suffixes include source extensions, or missing tests if real lit suffixes are removed.

## Test/Build Signals
Test signal is lit discovery showing no direct `.cpp` tests under `test/lib` while normal `.mlir`/Fortran tests remain discoverable.
