# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-vars.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-vars.c`
Purpose: basic C test for static local/global lowering, shadowing in nested scopes, and simple arithmetic on statics. Important symbols are function-local globals `@func1.i`, `@func1.j`, shadowed variants `.1`/`.2`, and increment lowering via `cir.get_global`, `cir.load`, `cir.inc`, `cir.store`. Integration role: this is a foundational naming/linkage test for C statics in CIR. Risks/study notes: shadowing is the main naming hazard; behavior is otherwise straightforward.
