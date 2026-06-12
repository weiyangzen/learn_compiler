# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MinMaxUseInitializerListCheck.cpp

## Purpose
Implements `modernize-min-max-use-initializer-list`, replacing nested `std::min` or `std::max` calls with initializer-list overloads when safe.

## Important APIs/data structures
`FindArgsResult` records first/last value arguments, optional comparator, and flattened argument list. `findArgs` handles ordinary two/three argument calls and calls already using `std::initializer_list`. `generateReplacements` recursively removes nested calls and inserts casts where argument types differ from result type.

## Control flow
Construction reads options for ignoring non-trivial result types and large trivial types, and initializes `IncludeInserter`. `registerMatchers` finds top-level `std::min`/`std::max` calls containing nested same-name calls or initializer-list arguments, excluding nested parents. `check` flattens arguments, generates replacements, returns if no nested call was found, inserts `<algorithm>`, adds braces around top-level arguments if needed, and emits removal/replacement fix-its.

## Dependencies
Depends on AST matchers, lexer/source manager, `../utils/ASTUtils.h` for comparator identity, `../utils/LexerUtils.h`, and include insertion.

## Integration points
The header exposes C++11 gating and options. Fix-its interact with `<algorithm>` include management.

## Risks
Initializer-list overloads can copy values; options avoid non-trivial and large trivial types by default. Comparator mismatch prevents flattening. Type casts are inserted to keep initializer-list element type consistent.

## Test/build signals
Tests should cover nested min/max shapes, existing initializer lists, comparator equality/mismatch, type casts, ignore options, include insertion, and top-level matcher suppression for inner calls.
