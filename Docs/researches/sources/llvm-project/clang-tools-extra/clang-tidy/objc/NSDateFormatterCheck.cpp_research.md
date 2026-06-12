# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/NSDateFormatterCheck.cpp

## Purpose
Checks literal date format strings passed to `NSDateFormatter setDateFormat:` for invalid or suspicious Unicode date pattern combinations.

## Important APIs/Data Structures
Uses `ValidDatePatternChars`, `isValidDatePattern`, and an Objective-C message matcher binding an `ObjCStringLiteral`.

## Control Flow
Matcher finds literal format arguments; `check` reads the string and emits diagnostics for invalid letters and specific problematic combinations involving week-year, month, day, quarter, and week fields.

## Dependencies
Depends on Objective-C AST matchers and LLVM algorithms.

## Integration Points
Registered as `objc-nsdate-formatter`.

## Risks
Only literal Objective-C strings are checked; escaped/quoted pattern semantics are simplified to character presence checks.

## Test/Build Signals
Tests should cover invalid letters, each warning combination, valid patterns, and nonliteral arguments.
