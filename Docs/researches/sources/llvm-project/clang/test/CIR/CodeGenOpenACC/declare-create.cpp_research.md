# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-create.cpp

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-create.cpp`
- Purpose: tests `#pragma acc declare create(...)` across globals, namespaces, anonymous namespaces, static data members, member functions, and free functions.
- Important symbols/configuration: top-level globals and `Struct` static members, plus local/function declarations; coverage includes default `create` and `create(zero: ...)`.
- Global integration role: top-level declarations synthesize `acc.global_ctor` and `acc.global_dtor`; ctor uses `acc.create` + `acc.declare_enter`, dtor uses `acc.getdeviceptr` + `acc.declare_exit` + `acc.delete`.
- Function/local integration: local `declare create` similarly emits `acc.create` + `acc.declare_enter` and cleanup-only `acc.delete`; unlike `copyout`, no host copy-back is checked.
- Bounds/modifier details: `[1:1]` sections are represented through explicit `acc.bounds`; `zero` is carried as a modifier on create/delete ops and is checked for globals and locals.
- Risks/study notes: this file separates pure device allocation lifetime from transfer semantics, so it is useful for spotting regressions where the compiler accidentally emits copy ops for `create`; like sibling tests, cleanup nesting is a first-class concern.
