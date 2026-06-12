# Research: sources/llvm-project/clang-tools-extra/clang-tidy/NoLintDirectiveHandler.cpp

## Purpose
`NoLintDirectiveHandler.cpp` implements parsing and caching of `NOLINT`, `NOLINTNEXTLINE`, `NOLINTBEGIN`, and `NOLINTEND` comments for diagnostic suppression.

## Important APIs/Data Structures
Important internal types/functions are `NoLintType`, `strToNoLintType()`, `trimWhitespace()`, `NoLintToken`, `getNoLints()`, `NoLintBlockToken`, `makeNoLintError()`, `formNoLintBlocks()`, and `NoLintDirectiveHandler::Impl`. The public method is `shouldSuppress()`.

## Control Flow
`shouldSuppress()` refuses to suppress errors, then checks the diagnostic spelling location and macro expansion chain. `diagHasNoLint()` decomposes the spelling location to a file and offset, obtains the buffer with or without IO, checks the current line for `NOLINT`, the previous line for `NOLINTNEXTLINE`, and optionally checks cached whole-file block ranges. Block generation parses all NOLINT tokens, matches BEGIN/END by stack and identical check lists, and records malformed block diagnostics.

## Dependencies
It depends on Clang source management, diagnostics, tooling diagnostics, LLVM string utilities/switch/maps, and `CachedGlobList` for check-name matching.

## Integration Points
It is called by `ClangTidyContext::shouldSuppressDiagnostic()` and therefore by `ClangTidyDiagnosticConsumer` for every non-error diagnostic. The generated `clang-tidy-nolint` diagnostics are re-emitted through the context.

## Risks
Scanning is textual and looks for uppercase `NOLINT` tokens in buffers. Whole-file block parsing is cached by filename and can be skipped when IO is disallowed or block support is disabled. BEGIN/END check lists must match exactly after whitespace trimming. Macro diagnostics require walking expansion locations carefully.

## Test/Build Signals
Test signals include line-level suppression, next-line suppression, block suppression, unmatched block diagnostics, check-list glob behavior, macro-origin suppression, no suppression for errors, and behavior when source buffers are not loaded and IO is disabled.

