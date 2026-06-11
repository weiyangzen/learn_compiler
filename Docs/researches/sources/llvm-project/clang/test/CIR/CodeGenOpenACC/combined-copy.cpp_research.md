# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.cpp

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.cpp`
- Purpose: C++-specific companion to `combined-copy.c`, focused on member access through implicit/explicit `this` within inline and out-of-line member functions.
- Important symbols/configuration: `StructTy::InlineFunc` and `StructTy::OutlineFunc` check that unqualified members like `scalarMember` and explicit `this->arrayMember[2]` both lower to the same addressed members; `InnerStructTy iSTy` adds nested-member coverage.
- Dependencies: C++ method lowering to CIR (`this` alloca/load), OpenACC combined constructs with `copy`, `cir.get_member`, and array-section `acc.bounds`.
- Integration role: verifies that OpenACC data-clause name resolution and address computation work inside C++ instance methods, not just free functions/C structs.
- Risks: exact output is duplicated heavily between inline and outline methods, so any representation change requires many synchronized edits; test assumes canonical naming uses `this->...` even for unqualified member references.
- Study notes: the main thing to watch is how member lookup is normalized: both `scalarMember` and `this->scalarMember` are expected to produce the same pointer plus the same clause name string.
