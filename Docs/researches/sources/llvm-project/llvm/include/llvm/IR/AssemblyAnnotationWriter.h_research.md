# Research: sources/llvm-project/llvm/include/llvm/IR/AssemblyAnnotationWriter.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/AssemblyAnnotationWriter.h`
- Purpose: callback interface for injecting custom annotations into LLVM assembly printing.
- Important symbols: `AssemblyAnnotationWriter` virtual hooks `emitFunctionAnnot`, `emitBasicBlockStartAnnot`, `emitBasicBlockEndAnnot`, `emitInstructionAnnot`, `printInfoComment`.
- Dependencies: only forward declarations plus `Compiler.h`.
- Integration role: used by assembly writers/printers to let clients decorate `.ll` output without changing core printing logic.
- Risks: comments explicitly warn that emitted text is generally not parseable by the assembly parser; implementations should usually emit comments only.
- Study notes: all hooks default to no-op, so subclasses can override only the granularity they need. `printInfoComment` targets right-of-line comments, while the others inject before/after structural IR entities.
