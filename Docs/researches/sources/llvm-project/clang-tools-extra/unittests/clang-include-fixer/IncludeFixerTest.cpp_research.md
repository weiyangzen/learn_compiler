# Research: sources/llvm-project/clang-tools-extra/unittests/clang-include-fixer/IncludeFixerTest.cpp

## Purpose

This unit test exercises clang-include-fixer end to end on small in-memory source files. It feeds code with unresolved symbols to `IncludeFixerActionFactory`, uses an in-memory symbol index, applies generated replacements, and compares the rewritten source text.

## Important APIs and Data Structures

- `runOnCode` creates an `llvm::vfs::InMemoryFileSystem`, `FileManager`, `ToolInvocation`, fake source file, and fake headers.
- `runIncludeFixer` creates `SymbolInfo` and `SymbolAndSignals` entries, registers an `InMemorySymbolIndex` with `SymbolIndexManager`, runs `IncludeFixerActionFactory`, and applies `createIncludeFixerReplacements`.
- `IncludeFixerContext` stores discovered header candidates.
- `RewriterTestContext` and `tooling::applyAllReplacements` produce final source text.
- Symbol contexts use namespace and enum metadata from `find_all_symbols::SymbolInfo`.

## Control Flow

Each test passes a snippet to `runIncludeFixer`. The helper runs clang tooling with `-fsyntax-only`, captures include-fixer contexts, returns the original code if no headers are found, otherwise computes replacements and applies them. Test cases cover typo correction, incomplete types, include path minimization, nested names, multiple missing symbols, scoped namespace candidates, enum constants, ignoring symbols already provided by a header, include sorting, preserving matched symbols, qualifier insertion, rewriting all safe instances, and avoiding qualifier insertion for incomplete-type member access.

## Dependencies

The file includes `InMemorySymbolIndex.h`, `IncludeFixer.h`, `SymbolIndexManager.h`, Clang tooling headers, `RewriterTestContext.h`, and GoogleTest. It depends on Clang tooling, virtual file systems, replacement application, clang-format-oriented include insertion behavior, and the find-all-symbols symbol model.

## Integration Points

This is a high-value integration test between diagnostics for missing symbols, symbol-index lookup, include insertion, namespace qualifier repair, and replacement application. It also checks include spelling under `-I`, `-isystem`, and `-iquote` style arguments.

## Risks

The tests compare exact rewritten text, so include sorting, formatting, or qualifier policy changes can break many expectations. The fake symbol index is intentionally small and may not represent production ranking complexity. Several comments mark known limitations around macro handling and full-match support.

## Test and Build Signals

The file contributes `TEST(IncludeFixer, ...)` cases to the `ClangIncludeFixerTests` target. Passing tests signal that include-fixer can still produce expected edits for representative unresolved-symbol scenarios.
