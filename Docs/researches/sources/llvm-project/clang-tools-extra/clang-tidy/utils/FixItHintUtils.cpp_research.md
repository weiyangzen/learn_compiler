# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FixItHintUtils.cpp

## Purpose
`FixItHintUtils.cpp` implements low-level fix-it helpers used by clang-tidy checks when rewriting declarations and expressions. It focuses on safe source insertions for references, CVR qualifiers, parenthesization decisions, and pointer dereference text.

## Important APIs/data structures
- `changeVarDeclToReference()` inserts `&` before a variable name, with special handling for parameter packs where `...` precedes the identifier.
- `addQualifierToVarDecl()` chooses where to insert a qualifier such as `const` based on `QualifierTarget` and `QualifierPolicy`.
- `areParensNeededForStatement()` classifies expressions that must be parenthesized when embedded in another expression.
- `formatDereference()` produces textual `*expr` replacements and strips leading address-of or trailing overloaded `->` forms when possible.
- Internal helpers classify value, pointer, reference, array, member pointer, and function pointer types and reject invalid or macro source locations.

## Control flow
Reference conversion starts from `VarDecl::getLocation()`, checks the previous token, and inserts after the prior token unless an ellipsis requires insertion before it. Qualifier insertion strips parens from the declared type, dispatches by type category, then asks lexer utilities to find type starts, reference tokens, or `*` tokens. Dereference formatting first simplifies `&x` to `x`, then uses source text and parenthesis heuristics to build a safe replacement.

## Dependencies
The file depends on Clang AST types, `ASTContext`, `Lexer`, `tooling::fixit::getText`, and local `LexerUtils` token-search helpers. It also relies on Clang source-location validity and macro detection to decide whether fixes are safe.

## Integration points
This implementation backs the declarations in `FixItHintUtils.h` and is reused by checks that add `const`, convert variables to references, or replace pointer-style expressions. `FormatStringConverter.cpp` uses `formatDereference()` when removing string `c_str()` calls through pointer-like receivers.

## Risks
Fixes are intentionally refused for invalid or macro locations, so callers must handle `std::nullopt`. The qualifier logic assumes the variable declaration is isolated in written code; multi-declarator declarations, complicated typedefs, and macro-generated declarations may not be fixable. Textual dereference formatting depends on recoverable source text and conservative parenthesis heuristics.

## Test/build signals
Build coverage comes from the clang-tidy utils library. Useful test signals are clang-tidy checks that exercise const insertion, pointer/reference declarations, parameter packs, macro ranges, overloaded operators, and `formatDereference()` output.
