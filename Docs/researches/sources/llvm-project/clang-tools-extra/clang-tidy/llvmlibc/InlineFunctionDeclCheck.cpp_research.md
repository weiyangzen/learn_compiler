# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/InlineFunctionDeclCheck.cpp

## Purpose
Implements a check that inline functions in LLVM libc headers are tagged with the `LIBC_INLINE` macro.

## Important APIs/Data Structures
Important APIs are `getLastTemplateParameterList`, matcher registration for non-deleted `functionDecl`, header-file filtering, lambda exclusion, source-buffer prefix checking, and insertion fix-it generation.

## Control Flow
The matcher binds all non-deleted functions. `check()` ignores non-inline functions, moves the insertion point after any template parameter list, keeps only spelling locations in configured header extensions, skips lambda call operators, reads source text at the file location, accepts declarations already starting with `LIBC_INLINE`, and otherwise inserts `LIBC_INLINE ` at the beginning of the declaration.

## Dependencies
Depends on Clang AST matchers, template parameter APIs, `FileExtensionsUtils`, `LexerUtils`, `FullSourceLoc`, and clang-tidy diagnostics.

## Integration Points
Registered as `llvmlibc-inline-function-decl`. It enforces LLVM libc header style and uses `TK_IgnoreUnlessSpelledInSource` from the header to avoid implicit functions.

## Risks
The prefix check is textual and assumes no leading attributes/comments before the macro at the chosen location. Template handling uses the last template parameter list, which is important for constrained or templated functions.

## Test/Build Signals
Build signal is llvmlibc module compilation. Tests should cover inline free functions, templates, class methods, lambdas, source vs presumed header locations, already tagged functions, and deleted functions.
