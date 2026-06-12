# Research: sources/llvm-project/clang-tools-extra/clangd/CodeCompletionStrings.cpp

## Purpose
This file translates clang `CodeCompletionString` and declaration comments into clangd-friendly documentation, signatures, snippets, and return-type strings. It isolates the chunk-walking rules needed by completion and signature help from the larger ranking/merging logic.

## Important APIs and Data Structures
Public functions implemented here are `getDocComment()`, `getDeclComment()`, `getSignature()`, `formatDocumentation()`, and `getReturnType()`. Internal helpers include `isInformativeQualifierChunk()`, `appendEscapeSnippet()`, `appendOptionalChunk()`, `looksLikeDocComment()`, and `shouldPatchPlaceholder0()`. The core data model is clang's `CodeCompletionString::Chunk`, with special handling for typed text, placeholders, optional chunks, informative chunks, result types, punctuation, and Objective-C selector fragments.

## Control Flow
Documentation lookup first rejects non-declaration completion results, then finds a raw comment for the declaration or, for doxygen parameter/template-parameter docs, the declaration context. Comments are formatted, filtered for meaningful content, and UTF-8 repaired if needed. `getSignature()` walks completion chunks, omits the typed name, moves leading qualifiers into `RequiredQualifiers`, emits display text into `Signature`, emits escaped LSP snippet placeholders into `Snippet`, skips informative qualifier clutter, truncates function argument snippets when requested, and handles Objective-C multi-fragment selectors. Pattern completions may convert the last placeholder to `$0` to leave the cursor inside generated statement bodies. `formatDocumentation()` prepends annotations before any doc comment, and `getReturnType()` returns the first `CK_ResultType` chunk.

## Dependencies
The file depends on clang AST comments, raw comment lookup, clang-c cursor kinds, `Config::current()` for comment-format policy, `SymbolDocumentation` visitors for doxygen parameter extraction, LLVM JSON UTF-8 checks, and clang `CodeCompleteConsumer` chunk definitions.

## Integration Points
`CodeComplete.cpp` calls these helpers while building `CodeCompletion` objects and while producing signature help. Documentation formatting affects LSP hover-like completion docs and signature docs. The doxygen parameter path integrates with clangd's documentation configuration and the symbol-documentation visitor used elsewhere.

## Risks
Chunk semantics are subtle and clang API changes can alter snippet/signature output. Objective-C selector handling is stateful and can misclassify typed text vs prior informative selector fragments. Snippet escaping must preserve valid LSP snippet syntax for `$`, `}`, and backslashes. Comments from PCH are intentionally asserted away because loading them is racy/slow; stale header comments may therefore be missing. `IncludeFunctionArguments=false` truncation depends on seeing a left parenthesis in the expected declaration chunk order.

## Test and Build Signals
Tests should cover C++ functions, templates, constructors/destructors, code patterns, optional/default arguments, result types, Objective-C methods/declarations, doxygen parameter docs, annotations, malformed/non-UTF8 comments, and snippet escaping. Build failures usually indicate clang `CodeCompletionString` or comment AST API changes.
