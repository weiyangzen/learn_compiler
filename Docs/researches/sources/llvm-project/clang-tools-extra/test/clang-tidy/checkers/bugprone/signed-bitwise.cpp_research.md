# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-bitwise.cpp

## Purpose
This is the main C++ test for `bugprone-signed-bitwise`, covering signed operands in binary and unary bitwise operations while avoiding stream-operator false positives.

## Important APIs and Data Structures
Important constructs include signed and unsigned integers, signed and unsigned chars, overloaded stream-like `operator<<`/`operator>>`, classic enums, explicitly signed enums, and enum initializer expressions.

## Control Flow
The test checks `&`, `|`, `^`, shifts, compound assignments, and unary `~`. It verifies warnings for signed integer operands, no warnings for unsigned-only byte operations, no warnings for overloaded stream insertion/extraction, and signed-enum diagnostics.

## Dependencies
It depends on the target specified in the RUN line and C++ operator overload resolution.

## Integration Points
It integrates expression signedness analysis with overloaded operators, char types, enum types, and compound assignment operators.

## Risks
Risks include treating overloaded stream operators as bitwise shifts, missing signedness after integer promotions, or warning inconsistently on enum construction.

## Test/Build Signals
Signals are expected warnings naming binary or unary bitwise signed operands and no warnings for stream-like calls and unsigned-only operations.
