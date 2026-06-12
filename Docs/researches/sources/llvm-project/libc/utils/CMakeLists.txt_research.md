# Research: sources/llvm-project/libc/utils/CMakeLists.txt

## Purpose
- Adds utility subdirectories for libc support tooling from this scoped file.

## Important APIs/Data Structures
- Uses `add_subdirectory(hdrgen)` and includes commented-out MPFR/MPC subdirectory hooks.

## Control Flow
- Only active commands are executed by CMake; commented MPFR/MPC wiring documents optional utility integration but does not register it here.

## Dependencies
- No `libc.*` dependency labels were detected in this file.

## Integration Points
- This file integrates sources into CMake targets; only commands present in the listed file were considered.

## Risks
- MPFR/MPC utilities in the listed files may not be built unless their subdirectories are enabled elsewhere.

## Test/Build Signals
- CMake commands detected: 5; target-like entries detected: 3; file length: 6 lines.
