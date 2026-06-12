# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UseInternalLinkageCheck.h

## Purpose
Declares the `misc::UseInternalLinkageCheck` clang-tidy check, which detects declarations that can be made internally linked.

## Important APIs/data structures
The class derives from `ClangTidyCheck` and overrides `registerMatchers`, `check`, `storeOptions`, and `getCheckTraversalKind`. It defines `FixModeKind` with `None` and `UseStatic`, plus private option state for `FixMode`, `AnalyzeFunctions`, `AnalyzeVariables`, and `AnalyzeTypes`.

## Control flow
The header establishes the public lifecycle used by clang-tidy: construction reads options in the implementation, matcher registration finds candidate declarations, and `check` emits diagnostics. Traversal is constrained to `TK_IgnoreUnlessSpelledInSource`.

## Dependencies
Depends only on `../ClangTidyCheck.h` at declaration time. AST matcher types are referenced through the base API.

## Integration points
The implementation specializes option mapping for `FixModeKind`; module registration instantiates this class under the `misc-use-internal-linkage` check name.

## Risks
Because the header stores analysis toggles as `const bool`, option values are fixed for each check instance. Any new analysis category must update both the header and option persistence.

## Test/build signals
Header compilation validates clang-tidy base API compatibility. Tests should ensure traversal behavior avoids implicit AST nodes and option serialization names remain stable.
