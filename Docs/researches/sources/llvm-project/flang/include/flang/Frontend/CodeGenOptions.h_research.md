# Research: sources/llvm-project/flang/include/flang/Frontend/CodeGenOptions.h

## Purpose
This header defines frontend-owned code generation configuration for Flang's LLVM middle-end and backend. It stores command-line-driven options for optimization, debugging, profiling, target code model, plugins, remarks, offload objects, and lowering/codegen policies.

## Important APIs/Data Structures
`CodeGenOptionsBase` is generated from `CodeGenOptions.def` bitfields. `CodeGenOptions` adds vectors and strings for pass plugins, offload objects, builtin bitcode libraries, dependent libs, temp paths, command-line recording, DWARF flags, profile paths, optimization remark controls, and split DWARF files. `OptRemark` stores remark kind, pattern, and compiled regex. `ComplexRangeKind` selects complex division strategy.

## Control Flow
`CodeGenOptions.def` is included to produce storage and enum accessors. The constructor initializes defaults in the implementation. Helper predicates such as `hasProfileIRUse()` query enum-backed profile state for backend setup.

## Dependencies
The header depends on Flang OpenMP utilities and FP behavior, LLVM debug/codegen/driver/target options, regex support, and sanitizer options. `getCodeModel` converts string input into an LLVM code model.

## Integration Points
`CompilerInvocation` owns a `CodeGenOptions` instance. `LoweringBridge` receives codegen options during construction, and `CodeGenAction`/backend pipelines use them when lowering, optimizing, emitting IR/bitcode/object/assembly, embedding offload objects, linking bitcode, and loading pass plugins.

## Risks
The class mirrors some Clang concepts locally, so drift from LLVM/Clang option semantics can create behavioral mismatches. Regex-backed optimization remarks require validation before use. Profile and LTO fields must remain consistent with driver parsing and backend pipeline expectations.

## Test/Build Signals
Driver and frontend tests should verify that command-line options populate `CodeGenOptions` correctly and affect emitted pipeline behavior. Build signals include macro expansion from `CodeGenOptions.def` and compatibility with LLVM enum definitions.
