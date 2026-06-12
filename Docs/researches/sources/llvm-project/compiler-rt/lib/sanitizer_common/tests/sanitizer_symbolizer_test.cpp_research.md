# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_symbolizer_test.cpp

## Purpose
This unit test covers low-level parser helpers and demangling entry points used by sanitizer symbolizers.

## Important APIs/Data Structures
It exercises token extraction helpers from `sanitizer_symbolizer_internal.h`, internal allocator setup, integer/uptr extraction routines, delimiter-aware token parsing, and `DemangleSwiftAndCXX`.

## Control Flow
Tests feed small strings into extraction functions, verify parsed token boundaries and numeric values, and check demangling paths for Swift and C++-style names.

## Dependencies
The file depends on sanitizer internal allocator and symbolizer internals plus GoogleTest.

## Integration Points
These helpers support external and internal symbolizer protocol parsing and report rendering.

## Risks
Parser tests are narrow but important; symbolizer protocol changes can require updated token expectations. Demangling behavior may depend on linked runtime support.

## Test/Build Signals
Passing indicates symbolizer internal parsing helpers and the combined Swift/C++ demangling wrapper behave for the covered inputs.
