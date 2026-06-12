# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/RuntimeFunctions.inc

## Purpose
`RuntimeFunctions.inc` lists known Fortran runtime I/O functions recognized by the runtime-call attribute pass.

## Important APIs/data structures
The file is a macro include requiring `KNOWN_IO_FUNC` and `KNOWN_RUNTIME_FUNC` to be defined before inclusion. It expands a comma-separated list of `KNOWN_IO_FUNC(...)` entries such as begin/end I/O statement functions, input/output routines for intrinsic and descriptor types, inquiry helpers, and I/O setter routines.

## Control flow
Including code defines the macros to generate tables, switch entries, or metadata. The include validates macro definitions with preprocessor `#error`, emits the function list, then undefines both macros.

## Dependencies
It has no direct C++ includes but depends on the includer to define the required macros and to interpret the generated entries.

## Integration points
`SetRuntimeCallAttributesPass` uses this list to recognize runtime calls and apply LLVM-facing attributes.

## Risks
Adding a function requires ensuring the attribute computation callbacks are correct for that function, as warned in the file. Missing runtime functions will not receive intended call attributes; incorrect classification can enable invalid backend optimizations.

## Test/build signals
Build catches missing macro definitions. Runtime-call attribute tests should check representative known I/O functions receive expected attributes and unknown functions are left unchanged.
