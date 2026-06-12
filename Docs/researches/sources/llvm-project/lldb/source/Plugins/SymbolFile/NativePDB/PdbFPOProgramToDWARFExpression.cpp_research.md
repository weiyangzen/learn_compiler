# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbFPOProgramToDWARFExpression.cpp

## Purpose
`PdbFPOProgramToDWARFExpression.cpp` translates PDB frame-pointer-omission programs into DWARF expression bytecode. NativePDB uses this to evaluate VFrame-based variable locations.

## Important APIs/data structures
The public function is `TranslateFPOProgramToDWARFExpression`. Internally, `ResolveLLDBRegisterNum` maps FPO register names to LLDB register numbers through CodeView register-name tables and `GetLLDBRegisterNumber`. `ResolveFPOProgram` parses an FPO postfix program into expression nodes, resolves symbols to previous assignments or registers, and returns the requested assignment subtree.

## Control flow
Translation parses the whole FPO program with `postfix::ParseFPOProgram`. For each assignment, it resolves symbol references either to previously parsed subtrees or to architecture-specific registers. When the target assignment name matches the requested register name, translation stops and emits the resolved node tree to the output stream with `ToDWARF`.

## Dependencies
The implementation depends on `PdbFPOProgramToDWARFExpression.h`, `CodeViewRegisterMapping`, LLDB `PostfixExpression` nodes and DWARF emitter, LLDB `Stream`, LLVM CodeView register-name tables, target triples, dense maps, string helpers, and scoped-printer support.

## Integration points
`DWARFLocationExpression.cpp` calls this helper to build VFrame-relative expressions, currently targeting `$T0` as the pseudo-register that holds the VFrame value.

## Risks
Unsupported register names or unresolved FPO symbols cause translation failure. Architecture handling maps only ARM64 specially and defaults other architectures to x64 CodeView register names, which may be too broad. The translation depends on assignment order for resolving dependent subtrees.

## Test/build signals
Tests should include FPO programs with dependent assignments, register references, target `$T0` resolution, unsupported registers, and architecture-specific register names. End-to-end signals are correct evaluation of VFrame-relative locals in optimized PDBs.
