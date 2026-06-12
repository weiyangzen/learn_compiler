# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/implicit-bool-conversion-allow-logical-operators.c

## Purpose
This C23 test verifies `AllowLogicalOperatorConversion` for `readability-implicit-bool-conversion`. It ensures logical operator results can initialize, pass, or return `bool` without diagnostics while unrelated implicit conversions still warn.

## Important APIs/Data Structures
Fixtures include `function_taking_bool`, `returns_bool`, `returns_int`, local `bool` variables, logical expressions using `||`, `&&`, and `!`, integer arithmetic, bitwise operators, and bool-to-int conversion.

## Control Flow
The test groups allowed logical-or, logical-and, logical-not, literal, nested, call-argument, and return cases. It then runs negative controls for plain int-to-bool, arithmetic-to-bool, bitwise-to-bool, and bool-to-int conversion.

## Dependencies
The file depends on `%check_clang_tidy`, C23-or-later mode, and inline `AllowLogicalOperatorConversion: true`.

## Integration Points
It integrates C bool handling with logical operator result classification in the implicit-bool-conversion checker.

## Risks
Logical operators in C have integer result semantics in some language modes, so the option must suppress only the intended logical-expression conversions. Over-suppression could hide arithmetic or bitwise conversions.

## Test/Build Signals
The `RUN:` line invokes the checker. The absence of diagnostics in logical sections and expected warnings/fixes in the negative sections are the signals.
