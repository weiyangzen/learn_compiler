# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/OperatorsRepresentationCheck.cpp

## Purpose
Implements a C++ readability check that enforces configured traditional or alternative token spellings for selected unary, binary, and overloaded operators.

## Important APIs/Data Structures
Static operator tables map traditional spellings to alternatives, such as `&&` to `and`, `!` to `not`, and `^=` to `xor_eq`. Custom AST matchers compare an operator’s semantic kind with the source spelling at its operator location. Parsed option lists are stored as `BinaryOperators` and `OverloadedOperators`.

## Control Flow
Construction parses configured operator lists and removes invalid entries. Matcher registration is split across binary, unary, and overloaded operators and only adds matchers for enabled operators. `check` retrieves the operator location, gets the token spelling, translates it, adjusts spacing when replacing symbolic tokens with word tokens, and emits a fix-it replacement.

## Dependencies
Depends on clang AST context, AST matchers, lexer source text, clang-tidy option parsing utilities, LLVM array/STL helpers, and C++ operator enums.

## Integration Points
The check is C++-only and uses `TK_IgnoreUnlessSpelledInSource`. It integrates with clang-tidy options `BinaryOperators` and `OverloadedOperators`, serialized back as string lists.

## Risks
Token spelling extraction must use spelling locations to handle macros correctly, and macro locations are skipped in `check`. Word-operator replacements need separator-aware spacing to avoid token concatenation. Configuration only enables known operator pairs.

## Test/Build Signals
Tests should cover every supported operator pair, unary and overloaded operators, invalid config entries, macro locations, spacing around alternative tokens, and option serialization.
