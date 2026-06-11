# Research: sources/llvm-project/llvm/include/llvm/LinkAllIR.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/LinkAllIR.h`
Purpose: force archive linkage of core IR/VMCore translation units so global registries and static initializers are retained in tools. Important symbol: anonymous-namespace `ForceVMCoreLinking` global with constructor referencing `LLVMContext`, `Module`, `UnreachableInst`, and verifier pass creation. Dependencies: a wide set of IR/support headers plus `getNonFoldableAlwaysTrue()` to defeat DCE/WPO. Integration role: intended for tool `main` programs that link static LLVM libraries. Risks/study notes: header relies on global initialization side effects; including it broadly would create duplicate force-link globals and unnecessary binary bloat.
