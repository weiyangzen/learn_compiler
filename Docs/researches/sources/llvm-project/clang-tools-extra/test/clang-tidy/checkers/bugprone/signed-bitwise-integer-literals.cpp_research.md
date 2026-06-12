# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-bitwise-integer-literals.cpp

## Purpose
This C++11-or-later test checks `bugprone-signed-bitwise` with `IgnorePositiveIntegerLiterals: true`.

## Important APIs and Data Structures
Important expressions combine unsigned variables with positive unsigned literals, negative literals, positive signed literals, enum constants, shifts, unary `~`, and enum initializer expressions.

## Control Flow
The option suppresses warnings for benign positive integer literals such as `URes & 1`, `10 & 2`, `1 << 12`, and `~0`. The test still warns on negative literals, signed variables shifted by positive literals, and enum constants used as signed operands.

## Dependencies
It depends on clang literal signedness, enum value typing, and the checker option that ignores positive integer literals.

## Integration Points
It integrates literal-filter configuration with regular signed operand analysis.

## Risks
Risks include suppressing negative literals accidentally or still warning on positive literal-only expressions despite the option.

## Test/Build Signals
Signals are warnings for `-1`, `Int << 1`, `-1 & 1`, and `one << two`, with no warnings for the documented positive literal cases.
