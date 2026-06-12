# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-parentheses.cpp

## Purpose
Main coverage for `readability-redundant-parentheses`, detecting unnecessary parentheses around expressions while preserving meaningful or conventional parentheses.

## Important APIs/Data Structures
Uses expression statements, constants, declaration references, macro-expanded expressions, `std::max`/`std::min` stubs, member expressions, and helper macros `EXP` and `PAREN`.

## Control Flow
Positive examples expect warnings/fixes that remove redundant parentheses. Negative examples include macro forms, precedence-sensitive expressions, and allowed idioms such as min/max macro avoidance.

## Dependencies
Depends on clang expression parsing, source range replacement, macro classification, and default allowed-declaration configuration.

## Integration Points
Primary regression file for the check's balance between cleanup and preserving semantic/idiomatic grouping.

## Risks
Parentheses can affect precedence, macro expansion, and readability conventions. A naive deletion can change semantics or expose macro substitution issues.

## Test/Build Signals
Passing requires 21 warnings and 18 fix checks.
