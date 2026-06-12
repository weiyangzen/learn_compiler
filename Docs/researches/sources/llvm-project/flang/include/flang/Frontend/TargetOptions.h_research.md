# Research: sources/llvm-project/flang/include/flang/Frontend/TargetOptions.h

## Purpose
This header defines target selection and target-feature options for Flang frontend and backend setup.

## Important APIs/Data Structures
`TargetOptions` stores the target triple, CPU, CPU tuning name, ABI, target features as written on the command line, disabled real/integer kinds, AIX extended Altivec ABI mode, verbose assembly, and atomic memory/denormal controls.

## Control Flow
Driver parsing fills the fields, `CompilerInstance::setUpTargetMachine()` consumes them to create an LLVM target machine, and lowering/codegen receives them through `LoweringBridge` and backend setup.

## Dependencies
Only STL string/vector headers are directly included. The semantic meaning of fields is supplied by LLVM target setup and Flang lowering/codegen implementation.

## Integration Points
`CompilerInvocation` owns `TargetOptions`; `CompilerInstance` uses it for target machine creation and target feature strings. `LoweringBridge::create()` receives target options alongside target machine and codegen options.

## Risks
Feature strings are stored as written, so normalization and validation must occur during target setup. Disabled kind lists affect language type availability and must remain synchronized with target characteristics.

## Test/Build Signals
Tests should cover triple/CPU/feature propagation, disabled kind behavior, verbose assembly, AIX Altivec ABI, and atomic option effects on generated code or target metadata.
