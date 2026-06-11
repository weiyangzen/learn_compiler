# Research: sources/llvm-project/clang/test/CodeGen/2007-09-05-ConstCtor.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-09-05-ConstCtor.c`
Purpose: smoke test for local aggregate initialized from a `const` scalar. Key symbols are `vcgt`, `struct A a = { vcgt };`, `bar(&a);`; integration is constant propagation into stack init.
