# Research: sources/llvm-project/clang/include/clang/Sema/SemaInternal.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaInternal.h`
- Purpose: internal helper header for Sema implementation, mixing convenience predicates with typo-correction support and CUDA-mode filtering.
- Important symbols: `FTIHasSingleVoidParameter`, `FTIHasNonVoidParameters`, `DeclAttrsMatchCUDAMode`, `getDLLAttr`, `getDepthAndIndex` overloads, and the large `TypoCorrectionConsumer` class with nested `NamespaceSpecifierSet`.
- Dependencies: pulls in full `Sema.h`, `Lookup.h`, template AST, diagnostics, `TypoCorrection`, scope/specifier data, STL maps, and LLVM containers.
- Integration role: this is a private implementation surface rather than a public semantic subsystem; it packages recurring low-level queries plus the state machine for typo candidate collection and validation.
- Risks/study notes: `TypoCorrectionConsumer` is complex and stateful, with edit-distance maps, qualified-lookup fallback, saved stream positions, and namespace-specifier generation; this is a likely hotspot for subtle recovery behavior and performance tradeoffs.
