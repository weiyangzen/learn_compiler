# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ExpandMacro.cpp

## Purpose
Implements the `ExpandMacro` tweak, replacing a macro invocation under the cursor with the tokens from its expansion.

## Important APIs/data structures
- `class ExpandMacro : public Tweak` stores a `syntax::TokenBuffer::Expansion` and macro name.
- `findTokenUnderCursor` and `findIdentifierUnderCursor` locate the spelled identifier token touched by the cursor.

## Control flow
`prepare` finds an identifier token in the main file, asks the token buffer for an expansion starting there, stores the expansion and macro name, and succeeds only for macro invocations. `apply` concatenates expanded token text with spaces, computes the spelled macro range from first to last invocation token, and replaces that range.

## Dependencies
Depends on clangd `Tweak.h`, Clang source manager/token kinds/tooling replacements, syntax token buffer expansion mapping, and LLVM array/STL/error helpers.

## Integration points
Registered as a refactor action. It relies entirely on `ParsedAST::getTokens()` preserving macro expansion/spelling relationships.

## Risks
Spacing in the expanded replacement is simplistic: token texts are joined with single spaces. The code notes a selection-edge case where it can trigger at the end of a token. Nested or formatting-sensitive macros may produce valid but stylistically rough text.

## Test/build signals
Tests should cover object-like and function-like macros, cursor boundaries, non-identifier rejection, non-macro identifiers, macro argument spelling, and replacement ranges spanning full invocation tokens.
