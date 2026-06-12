# Research: sources/llvm-project/flang/lib/Decimal/CMakeLists.txt

## Purpose
Defines the `FortranDecimal` Flang library target.

## Important APIs/Data Structures
Uses `add_flang_library(FortranDecimal ...)` with sources `binary-to-decimal.cpp` and `decimal-to-binary.cpp`.

## Control Flow
No conditional logic. CMake registers one library target from the two conversion implementation files.

## Dependencies
Depends on the `add_flang_library` macro being defined by the surrounding Flang/LLVM CMake infrastructure and on the listed source files existing.

## Integration Points
The library implements decimal/binary floating-point conversion APIs used by Flang runtime, parsing, evaluation, or tooling components. The researched `big-radix-floating-point.h` is an internal helper for these sources.

## Risks
Target dependencies are implicit here; if the source files require additional linked libraries, those must be handled by `add_flang_library` defaults or elsewhere. Missing either source breaks the decimal library.

## Test/Build Signals
Successful build of `FortranDecimal` is the main signal. Decimal conversion unit tests and runtime/parser tests should link against and exercise this target.
