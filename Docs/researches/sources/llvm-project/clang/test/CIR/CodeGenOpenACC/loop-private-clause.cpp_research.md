# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-private-clause.cpp

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-private-clause.cpp`
- Purpose: validates generation and use of `acc.private.recipe` for scalar and array `private` clauses on OpenACC loops in C++.
- Important symbols/configuration: recipes are emitted for plain scalars, record types, and bounded arrays; notable behaviors are ctor emission for `NonDefaultCtor`, dtor emission for `HasDtor`, `acc.bounds` creation for array sections, and `acc.private ... recipe(...)` operands on `acc.loop`.
- Dependencies/integration: combines C++ object semantics with loop-clause lowering, using CIR `cir.alloca`, `cir.ptr_stride`, `cir.for`, ctor calls, and reverse-order destruction for bounded arrays.
- Risks/study notes: main hazards are recipe symbol stability, correct bound interpretation for `[1]` versus `[1:1]`, and preserving construction/destruction rules across elementwise array privatization; this file is the clearest reference for how typed private recipes get consumed by actual `acc.loop` ops.
