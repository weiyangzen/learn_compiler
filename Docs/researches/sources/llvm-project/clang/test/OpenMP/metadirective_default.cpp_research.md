# Research: sources/llvm-project/clang/test/OpenMP/metadirective_default.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_default.cpp`
- Purpose: LLVM IR codegen test proving `metadirective ... default(...)` selects either serial code, `parallel`, or `parallel for` depending on user condition truth.
- Important symbols/config: `func1`, `func2`, `func3`; `FileCheck` matches absence/presence of `__kmpc_fork_call`, outlined functions, and loop scheduling calls like `__kmpc_for_static_init_4` / `fini`.
- Dependencies/integration/risk: depends on OpenMP lowering to runtime calls rather than AST printing. Good study file for mapping directive choice to emitted IR shape; fragile around outlined function naming and loop-lowering details.
