# Research: sources/llvm-project/clang/test/OpenMP/metadirective_implementation_codegen.c

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_implementation_codegen.c`
- Purpose: C codegen test for metadirective selection on `implementation={vendor(...)/extension(...)}`.
- Important symbols/config: `vendor(llvm)` cases resolve to `parallel`; `extension(match_all)` and `match_none` intentionally differ in whether a parallel loop runtime is emitted. `CHECK-COUNT-6` constrains the number of `__kmpc_fork_call`s.
- Dependencies/integration/risk: depends on Clang-specific implementation traits and lowering behavior. Good for distinguishing implementation-trait evaluation from device traits; brittle if extension semantics are renamed or redefined.
