# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IsolateDeclarationCheck.cpp

## Purpose
Implements `readability-isolate-declaration`, which diagnoses `DeclStmt` nodes declaring multiple variables and rewrites them into one declaration statement per variable when token ranges can be recovered safely.

## Important APIs/Data Structures
Custom matchers identify multi-declaration variable-only `DeclStmt` nodes. `declRanges` computes source ranges for the shared type slice and each declarator slice. Helpers count written indirections, find pointer/reference tokens, reject member pointers, collect source snippets, and assemble isolated declarations.

## Control Flow
`registerMatchers` binds compound-statement child declarations that declare multiple variables. `check` emits the diagnostic, computes source ranges, extracts snippets, creates one declaration per variable, joins them with original indentation, and attaches a replacement fix-it for the whole declaration statement. It exits without fix-it when ranges are invalid, macro-involved, or unsupported.

## Dependencies
Uses AST matchers, Clang type APIs, `Lexer`, local `utils/LexerUtils.h`, LLVM `join`, and standard `optional`/vector types.

## Integration Points
Backs `IsolateDeclarationCheck.h`. It depends on source-token utilities shared by clang-tidy checks for previous/next token searches and macro/directive detection.

## Risks
Source slicing is complex for pointers, references, function pointers, arrays, parens, and initializers. Member pointers are known unsupported and rejected. The diagnostic is emitted before fix-it feasibility checks, so some warnings intentionally have no replacement.

## Test/Build Signals
Tests should cover plain declarations, pointer/reference mixtures, function pointers, arrays, paren-wrapped declarators, initializers, comments, indentation preservation, macros, directives, and member pointer rejection.
