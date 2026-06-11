# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeFunctionSig.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeFunctionSig.cpp`
- Represents procedure/member-function type records and synthesizes child `FunctionArg` symbols via a private wrapper/enumerator.
- `initialize()` resolves class parent for member functions and deserializes the `ArgListRecord`; exported properties include calling convention, return type, arg count, `this` adjustment, constructor flags, and `CxxReturnUdt`.
- Integration depends on TPI access and `SymbolCache`. Study note: function-arg children wrap real type symbols so lexical parentage matches DIA expectations rather than raw type ownership.
