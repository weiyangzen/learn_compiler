# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolAnnotation.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolAnnotation.h`
Concrete wrapper for `PDB_SymType::Annotation`. It is a very thin façade exposing address, data-kind, RVA, and VA accessors via forwarding macros and a dumper entry point. Dependencies are only `PDBSymbol`/`PDBTypes`; integration-wise it gives typed access to annotation records. Risk/study note: `getValue` is intentionally not forwarded here, implying annotation payload handling may be special or unsupported.
