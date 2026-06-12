# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/UseNewMLIROpBuilderCheck.h

## Purpose
Declares the MLIR OpBuilder migration check.

## Important APIs/Data Structures
`UseNewMlirOpBuilderCheck` derives from `utils::TransformerClangTidyCheck`, has a custom constructor that supplies a rewrite rule, and gates execution to C++.

## Control Flow
The class delegates matcher and edit flow to the transformer framework; the implementation builds the actual rewrite rule.

## Dependencies
Depends on `../utils/TransformerClangTidyCheck.h` for the transformer-backed clang-tidy base class.

## Integration Points
Registered by the LLVM module as `llvm-use-new-mlir-op-builder`.

## Risks
Because the class is transformer-backed, consumers should not expect `registerMatchers` or `check` overrides here. Any option support would need to be threaded through the rule constructor.

## Test/Build Signals
Build signal is LLVM module compilation with transformer libraries linked. Tests should confirm the C++ gate and transformer diagnostics.
