# Research: sources/llvm-project/clang/test/Sema/ms_class_layout.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms_class_layout.cpp`
- Purpose: comprehensive MS C++ class layout golden test including primary bases, virtual bases, vbtable/vftable pointers, vtordisp, and emitted LLVM types.
- Key symbols: classes `A`/`B`/`C`/`D`, structs `H`/`I`/`M`/`N`/`O`/`P`/`sd`/`EV`, plus `test1::C`.
- Integration/risk/study: this is ABI/layout infrastructure coverage, not ordinary semantics. It binds AST dump layout and LLVM type lowering together, so it is especially brittle but high-value.
