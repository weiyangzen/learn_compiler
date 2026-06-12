# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/misleading-indentation.cpp

## Purpose
Main test suite for `readability-misleading-indentation`, checking indentation mismatches around `if`/`else`, loops, nested statements, labels, macros, and braces.

## Important APIs/Data Structures
Uses simple functions and macros `E` and `BLOCK` to create indentation and expansion edge cases. The relevant structure is lexical source layout, not C++ runtime types.

## Control Flow
The file alternates positive examples that should warn about mismatched `if`/`else` or overly deep indentation with negative cases whose indentation is acceptable or macro-generated.

## Dependencies
Depends on clang source manager column data, token locations, and `%check_clang_tidy` with `-fno-delayed-template-parsing`.

## Integration Points
Provides broad regression coverage for a layout-sensitive readability check where diagnostics are derived from parsed control flow plus raw source columns.

## Risks
False positives can be common if tabs, macros, labels, or nested control statements are interpreted naively. False negatives can leave visually misleading code undetected.

## Test/Build Signals
Passing requires 9 expected warnings and no fix-it checks, since the check reports layout issues without rewriting code.
