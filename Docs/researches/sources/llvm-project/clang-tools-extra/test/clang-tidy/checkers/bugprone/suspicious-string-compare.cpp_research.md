# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-string-compare.cpp

## Purpose
This C++ fixture is the main coverage file for `bugprone-suspicious-string-compare`. It warns on misleading use of `strcmp`-family and `memcmp`-family return values.

## Important APIs/Data Structures
It declares size and locale stand-ins, static narrow/unsigned/wide strings, memory compare functions, narrow string comparisons, wide string comparisons, case-insensitive and platform-specific variants, plus namespaces/classes used for overload and member-call edge cases.

## Control Flow
The fixture checks calls in boolean contexts, logical-not expressions, comparisons to constants, explicit zero comparisons, nested expressions, and option-enabled warning modes. It includes both warning and no-warning examples.

## Dependencies
The RUN line configures `WarnOnImplicitComparison: true` and `WarnOnLogicalNotComparison: true` for `%check_clang_tidy`.

## Integration Points
It tests recognition of many compare APIs, overload resolution, namespace qualification, implicit boolean conversion, logical negation, constant comparison, and diagnostic/fix-it behavior under options.

## Risks
The checker must not reject legitimate ordering checks against zero. Platform-specific function names and custom overloads can easily cause missed diagnostics or accidental matches.

## Test/Build Signals
Passing means all configured warnings are emitted for suspicious compare-result usage and accepted idioms remain silent.
