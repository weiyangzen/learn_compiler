# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/split-dwarf-multiple-cu.ll

## Purpose
This LLVM IR test documents LLDB behavior for a DWO file containing multiple compile units, which is currently unsupported but must not crash or misreport variable details.

## Important APIs/data structures
The IR defines globals `@x1` and `@x2`, each attached to separate `DICompileUnit` metadata, and module flags for DWARF v4 debug info.

## Control flow
`llc` emits an object using split-DWARF cross-CU references, then LLDB performs verbose symbol lookups for `x1` and `x2`.

## Dependencies
It uses `llc`, `%lldb`, and `FileCheck`.

## Integration points
It targets LLDB split-DWARF error tolerance, symbol-table fallback, and behavior when full variable debug info cannot be resolved from a multi-CU DWO.

## Risks
Unsupported multi-CU DWO handling could crash, attach the wrong compile unit, or claim variable debug info that is not safely available.

## Test/build signals
The expected output finds one symbol each for `x1` and `x2`, while explicitly not printing `CompileUnit:` or `Variable:` details for either lookup.
