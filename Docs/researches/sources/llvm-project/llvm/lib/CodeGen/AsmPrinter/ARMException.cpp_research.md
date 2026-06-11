# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ARMException.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ARMException.cpp`
Implements ARM EHABI exception emission: function start/end directives, optional debug CFI emission, personality/handlerdata emission, LSDA/typeinfo serialization, and `emitCantUnwind` for functions not needing unwind entries. Key integration points are `beginFunction`, `markFunctionEnd`, `endFunction`, and `emitTypeInfos`; dependencies include `ARMTargetStreamer`, `AsmPrinter`, and DWARF/EH personality classification. Risks/study notes: EHABI and debug CFI coordination is constrained by asserts, personality emission depends on both landing pads and “needs unwind table” semantics, and the typeinfo emission order is target ABI-sensitive.
