# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-bitwise-bug34747.cpp

## Purpose
This C++ regression test covers bug 34747 for `bugprone-signed-bitwise`: overloaded stream insertion on `OutputStream<signed char>` must not be mistaken for built-in signed bitwise shift.

## Important APIs and Data Structures
The important data structures are template `OutputStream<C>` with `operator<<(C)` and template `foo<C>` whose constructor executes `o << 'x'`. The `silence_lit` function contains a real signed `&` warning so the test harness has one diagnostic to match.

## Control Flow
Instantiating `foo<signed char>` used to warn at the stream-like `operator<<` call; the file now expects no diagnostic there. The only expected warning is the ordinary signed bitwise `SValue & 1` in `silence_lit`.

## Dependencies
It depends on C++ template instantiation, overload resolution, and the checker's distinction between overloaded operators and built-in bitwise operators.

## Integration Points
It integrates a historical false-positive regression into the signed-bitwise suite.

## Risks
Risks include regressing to diagnose overloaded stream operators or removing the harness warning and making the test unable to validate output consistently.

## Test/Build Signals
Signals are no warning at `o << 'x'` and one expected warning at `SResult = SValue & 1`.
