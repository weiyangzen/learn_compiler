# Research: sources/icecream/tests/rawliterals.cpp

## Purpose
This fixture verifies that raw string literals survive preprocessing and remote compilation unchanged.

## Important APIs/Data Structures
- `main()` defines `const auto vert = R"(\n#hello)";`.

## Control Flow
- The program stores the raw literal, discards it with `(void)vert`, and returns `0`.

## Dependencies
- A C++11-or-newer compiler with raw string literal support.

## Integration Points
- Useful for testing source rewriting paths that might otherwise corrupt delimiters or embedded punctuation.

## Risks
- Any source mangling in the wrapper or transport path can break this kind of syntax.

## Test/Build Signals
- Successful compilation and execution imply raw literal syntax was preserved.
