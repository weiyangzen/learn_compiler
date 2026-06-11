# Research: sources/llvm-project/clang/test/CIR/CodeGen/pass-object-size.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pass-object-size.c`
Purpose: checks lowering of `pass_object_size` parameters from source attributes into hidden size operands. Important symbols/config are declarations `b`/`e` with `pass_object_size(0)` and `(2)`, constant-size call `b(&a)`, VLA calls using `cir.objsize max/min nullunknown`, and the expected `llvm.objectsize` intrinsics. Integration role: validates CIR ABI shaping for calls that synthesize object-size metadata and matches OGCG’s hidden-argument behavior. Risks/study notes: correctness hinges on selecting the right objectsize mode (`max` vs `min`) and keeping VLA object size dynamic instead of constant-folded.
