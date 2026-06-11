# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolVisitorCallbacks.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolVisitorCallbacks.h`
Purpose: defines the base callback interface for symbol visitors, with no-op defaults for every callback. Important symbols are `visitUnknownSymbol`, the two `visitSymbolBegin` overloads, `visitSymbolEnd`, and generated `visitKnownRecord` virtuals from `CodeViewSymbols.def`; dependencies are `SymbolRecord.h` and `Error`. Integration role is the root abstraction implemented by dumpers, mappers, serializers, and pipelines; risk is that implementers must understand which `visitSymbolBegin` overload a traversal uses.
