# Research: sources/llvm-project/clang/test/CIR/CodeGen/annotate-attribute.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/annotate-attribute.cpp`
- Purpose: ensures C++ ABI lowering accepts `cir::AnnotationAttr` on C++ entities without trying to transform it.
- Key symbols: annotated type `Tagged`, member `get`, static member `sget`, free function `use_tagged`, namespace global `ns::g`.
- Configuration: Android AArch64 target; checks CIR annotations on mangled C++ functions and global emission plus `@llvm.global.annotations`.
- Integration role: specifically covers CXX ABI lowering paths involving mangling, member functions, and namespace-scope globals.
- Risks/study notes: the comment makes the intent explicit: annotation attrs must be treated as already legal during `CXXABILowering`; missing that would fail on ordinary C++ constructs even if C tests passed.
