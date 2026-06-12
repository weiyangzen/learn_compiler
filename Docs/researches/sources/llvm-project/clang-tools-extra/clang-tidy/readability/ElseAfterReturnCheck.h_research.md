# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ElseAfterReturnCheck.h

## Purpose
Declares the clang-tidy check class for flagging `else` after an interrupting branch such as `return`, following LLVM style guidance.

## Important APIs/Data Structures
`ElseAfterReturnCheck` derives from `ClangTidyCheck` and overrides option storage, preprocessor callback registration, matcher registration, and match handling. It exposes `ConditionalBranchMap`, an `llvm::DenseMap<FileID, SmallVector<SourceRange, 1>>`, so the implementation can record preprocessor conditional blocks by file.

## Control Flow
The constructor initializes option-backed booleans. At runtime clang-tidy calls `registerPPCallbacks`, then `registerMatchers`, and later `check` for each matched `if` statement. The traversal kind is `TK_IgnoreUnlessSpelledInSource`, keeping analysis focused on source-spelled constructs rather than implicit nodes.

## Dependencies
Depends on `../ClangTidyCheck.h` for the check interface and LLVM `DenseMap`. The type declarations also rely on Clang source-location and matcher types through transitive clang-tidy headers.

## Integration Points
The implementation file fills in all overrides. The readability module creates this class when the `readability-else-after-return` check is enabled.

## Risks
The header exposes mutable preprocessor state through `PPConditionals`; changes to callback lifetime or traversal mode can affect fix-it safety. Option defaults are not visible here, so tests must exercise constructor behavior in the implementation.

## Test/Build Signals
Compilation validates the override signatures and `ConditionalBranchMap` type. Runtime tests should verify both diagnostics and fix-its with and without the two options.
