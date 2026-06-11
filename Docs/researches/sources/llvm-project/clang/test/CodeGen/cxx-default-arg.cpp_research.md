# Research: sources/llvm-project/clang/test/CodeGen/cxx-default-arg.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/cxx-default-arg.cpp`
Purpose: verifies default-argument emission is IR-equivalent whether omitted at call sites or made explicit via `DEFARG`. Important symbols: `f` with defaults from globals `x`, `s`, `c`, and macro gate `CLANG_GENERATE_KNOWN_GOOD`; integration role is ABI-sensitive call lowering coverage for scalars, structs, and complex numbers, with risk in argument elision order and default materialization.
