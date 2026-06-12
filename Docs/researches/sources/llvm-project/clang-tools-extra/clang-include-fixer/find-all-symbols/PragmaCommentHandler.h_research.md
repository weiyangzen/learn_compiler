# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/PragmaCommentHandler.h

## Purpose
The header defines `PragmaCommentHandler`, a Clang `CommentHandler` subclass that detects include-remapping pragmas in headers.

## Important APIs and Data Structures
The class has a constructor taking `HeaderMapCollector *` and overrides `bool HandleComment(Preprocessor &, SourceRange)`. Its only member is a constant raw pointer to the collector.

## Control Flow
The header-level contract says the handler determines when a different header should be included than the one directly defining a symbol. The implementation currently supports IWYU private pragmas only.

## Dependencies
It includes Clang source/preprocessor declarations and `<map>`, and forward-declares `HeaderMapCollector`.

## Integration Points
Find-all-symbols action setup can register this handler with the preprocessor. The resulting mappings are shared with path computation and symbol emission.

## Risks
Lifetime is external: the collector must outlive the handler. The class exposes no null-safety or ownership semantics. Future pragma support would need to preserve the existing IWYU behavior.

## Test/Build Signals
The build signal is successful compilation into the find-all-symbols library. Unit coverage should validate callback registration paths and collector lifetime assumptions indirectly through tool runs.
