# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/ImplicitConversionInLoopCheck.cpp

## Purpose
Implements a range-for diagnostic for const-reference loop variables that bind to temporaries created by implicit conversions from iterator dereference results.

## Important APIs/Data Structures
Important pieces are `isNonTrivialImplicitCast`, matcher bindings `faulty-var`, `init`, and `operator-call`, and `reportAndFix` diagnostic type computation.

## Control Flow
Matcher finds const-reference loop variables initialized from expressions containing iterator dereference operations. `check` unwraps cleanups, requires a materialized temporary, ignores no-op casts, and reports the matching const-reference type or suggests removing the reference.

## Dependencies
Depends on AST matchers, AST context/type APIs, and lexer includes.

## Integration Points
Integrated as a C++11 performance check.

## Risks
Risks include matcher comments noting limitations around implicit casts and user-defined conversions; the check reports guidance but does not emit a concrete fix-it.

## Test/Build Signals
Tests should cover pointer and iterator dereference, no-op casts, user-defined conversions, materialized temporaries, and valid matching reference types.
