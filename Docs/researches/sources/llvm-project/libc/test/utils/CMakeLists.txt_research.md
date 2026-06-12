# Research: sources/llvm-project/libc/test/utils/CMakeLists.txt

## Purpose
- Adds the scoped libc test utility subdirectories.

## Important APIs/Data Structures
- Uses `add_subdirectory(FPUtil)` and `add_subdirectory(UnitTest)`.

## Control Flow
- CMake descends into FPUtil and UnitTest in declaration order.

## Dependencies
- No `libc.*` dependency labels were detected in this file.

## Integration Points
- This file integrates sources into CMake targets; only commands present in the listed file were considered.

## Risks
- Subdirectory availability controls whether utility tests are discoverable.

## Test/Build Signals
- CMake commands detected: 2; target-like entries detected: 2; file length: 2 lines.
