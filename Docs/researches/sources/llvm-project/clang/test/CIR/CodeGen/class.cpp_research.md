# Research: sources/llvm-project/clang/test/CIR/CodeGen/class.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/class.cpp`
- Purpose: class-record representation coverage for incomplete classes, complete classes, inheritance, base access, and empty derived chains.
- Important symbols/config: `IncompleteC`, `CompleteC`, `Base`, `Derived`, `EmptyDerived`, `EmptyDerived2`; globals `p`, `cc`; functions `use`, `use_base`, `use_base_via_pointer`, `use_empty_derived2`.
- Dependencies/integration: CIR introduces explicit record metadata and `cir.base_class_addr`; LLVM/OGCG use GEPs over laid-out class types.
- Risks/study notes: this file is the basic study reference for CIR class type modeling. Incomplete classes are visible only in CIR type metadata, not LLVM structural types.
