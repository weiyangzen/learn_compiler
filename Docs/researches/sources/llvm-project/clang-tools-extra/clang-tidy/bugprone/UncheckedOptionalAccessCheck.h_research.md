# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UncheckedOptionalAccessCheck.h

## Purpose
Declares the optional access clang-tidy check and wires user options into the flow-sensitive model.

## Important APIs/data structures
`UncheckedOptionalAccessCheck` overrides matcher registration, diagnostics, C++ language gating, and inline option storage for `IgnoreSmartPointerDereference` and `IgnoreValueCalls`.

## Control flow
Construction initializes `UncheckedOptionalAccessModelOptions`; later callbacks use those options when the `.cpp` invokes the dataflow diagnoser.

## Dependencies
Includes `ClangTidyCheck.h`, AST match finder declarations, and `UncheckedOptionalAccessModel.h` from clang analysis.

## Integration points
Serves as the contract between clang-tidy configuration and the optional-access dataflow implementation.

## Risks
Inline option handling means option names are part of the stable behavior; changing model option fields requires updating this constructor and `storeOptions()` together.

## Test/build signals
Build verifies the model option type is available; behavior needs dataflow tests for both supported options.
