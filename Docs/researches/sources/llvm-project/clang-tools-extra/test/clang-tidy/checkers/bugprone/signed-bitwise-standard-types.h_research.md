# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-bitwise-standard-types.h

## Purpose
This header fixture provides standard-library-like enum definitions for the `signed-bitwise-standard-types.cpp` test.

## Important APIs and Data Structures
It is marked `#pragma clang system_header` and defines `std::locale::category`, `std::ctype_base::mask`, and `std::ios_base::{fmtflags,iostate,openmode}` as `enum ... : int` with flag-like values built from shifts and bitwise combinations.

## Control Flow
The header has no runtime control flow. Its declarations are parsed as system header content and expose signed enum operands and initializer expressions to the consuming test.

## Dependencies
It depends only on C++ enum syntax and system-header pragma behavior.

## Integration Points
It integrates with the signed-bitwise test as a controlled stand-in for implementation-dependent standard types.

## Risks
Risks include accidentally changing enum underlying types or flag expressions, which would alter the consuming test's expected signedness diagnostics.

## Test/Build Signals
Signals are produced by the companion test: diagnostics may reference expressions from this header when the checker is configured to inspect them.
