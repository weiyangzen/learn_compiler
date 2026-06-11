# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyout.cpp

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyout.cpp`
- Purpose: checks `#pragma acc declare copyout(...)` lowering in C++ for class members, locals, parameters, pointer sections, and nested scopes.
- Important symbols/configuration: same `HasSideEffects`/`Struct` scaffolding as related declare tests, but entry ops are `acc.create` tagged with `dataClause = acc_copyout`, and exit ops are `acc.copyout`.
- Lowering model: `declare copyout` allocates device storage without initial host transfer, using `acc.create` + `acc.declare_enter`; cleanup emits `acc.declare_exit token(...)` followed by `acc.copyout` back to host variables or bounded sections.
- Modifier coverage: verifies `always` and `alwaysout` attribute emission on both creation and copyout, including nested declarations inside out-of-line member and free-function bodies.
- Integration role: confirms CIR uses the same cleanup-scope machinery as `declare copy`/`copyin`, but with distinct entry/exit op selection appropriate for copy-out-only semantics.
- Risks/study notes: because entry is `create` rather than `copyin`, this test is good for distinguishing clause families that otherwise share the same cleanup-token structure; ordering of copyouts relative to nested scopes is the main regression surface.
