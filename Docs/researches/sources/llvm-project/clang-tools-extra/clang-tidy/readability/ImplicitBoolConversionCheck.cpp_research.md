# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ImplicitBoolConversionCheck.cpp

## Purpose
Implements a readability check that reports implicit conversions to and from `bool`, with fix-its that make comparisons, casts, or literal replacements explicit.

## Important APIs/Data Structures
Local matchers identify macro expansions, C mode, and `NULL` macro expansion. Helpers compute zero literals appropriate for source and destination types, detect logical-not inversion, decide needed parentheses and spaces, translate literals, and determine whether casts are allowed in conditions.

## Control Flow
`registerMatchers` creates one matcher for implicit casts to bool and another for implicit casts from bool, excluding macros, bitfields, explicit casts, template instantiations, compiler-generated functions, comparisons, and several language-specific cases. `check` dispatches to `handleCastToBool` or `handleCastFromBool`, where option gates may suppress condition/logical-operator conversions before diagnostics and fix-its are emitted.

## Dependencies
Depends on clang AST matchers, `ASTContext` parent lookup, `Lexer`, clang tooling fix-it helpers, `FixItHintUtils`, and standard queue traversal.

## Integration Points
The check supports C99/C23 and C++ modes through `isLanguageVersionSupported`. It interacts with clang-tidy option storage for condition allowances, logical-operator allowance, and literal suffix casing.

## Risks
Fix-it output is highly context-dependent: parentheses, unary `!`, C versus C++ casts, `nullptr` availability, uppercase suffixes, and macro spelling all matter. Parent traversal uses `TK_AsIs` to reason over implicit nodes, which can be fragile if AST shapes change.

## Test/Build Signals
Tests should cover integer, floating, pointer, member-pointer, bool literal, `NULL`, C and C++ modes, logical operators, condition options, bitfields, nested implicit casts, macros, and fix-it formatting.
