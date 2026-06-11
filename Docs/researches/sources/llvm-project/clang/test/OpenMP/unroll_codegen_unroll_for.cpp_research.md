# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for.cpp`
Purpose: verifies nested lowering for two consecutive `#pragma omp unroll partial` directives on an OpenMP `for`. Important symbols are the synthetic IV temporaries (`DOTUNROLLED_IV__UNROLLED_IV_I*`, `DOTUNROLL_INNER_IV*`) and metadata checks showing both inner and outer generated loops carry unroll count `2`. Dependencies/integration: OpenMP canonical loop formation, runtime static scheduling calls, and AST/PCH serialization preserving directive stacks. Risk/study note: the test depends on exact nesting depth and naming-independent control-flow structure, so it guards against accidental collapse of the double-unroll transform.
