# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBInterfaceAnchors.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBInterfaceAnchors.cpp`
Purpose: defines out-of-line virtual destructors for PDB interface classes so vtables are emitted in one object file. Key symbols are the defaulted destructors for `IPDBSession`, `IPDBDataStream`, `IPDBRawSymbol`, `IPDBLineNumber`, `IPDBTable`, `IPDBInjectedSource`, `IPDBSectionContrib`, and `IPDBFrameData`. Integration: pure ABI/ODR support, no runtime logic. Risks/study: if new abstract PDB interfaces are added and not anchored similarly, vtable emission may spread across TUs.
