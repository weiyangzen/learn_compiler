# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_20.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_20.cpp`
Purpose: validates mapping inside a class template with both template non-type and type parameters, covering member fields, locals, function args, pointer members, and multi-entry map clauses.

Important symbols/configuration: `template <int X, typename T> struct CC { T A; int A2; float *B; int foo(T arg); }`; `explicit_maps_template_args_and_members`. `CK21` uses `USE`/`NOUSE` variants to show when mapped entities are actually referenced in the region, including special handling for member `B[X:X+2]`, local VLA `la[X]`, pointer local `lb[:X]`, and combined `map(A, A2)`.

Dependencies/integration role: important integration test for template instantiation, member access lowering through `this`, and map-entry emission for both used and unused symbols in the same source.

Risks/study notes: dense and easy to misread because `X` is compiled into offsets and sizes. Study the comments above Region 02 and Region 05: they expose how `this`/member metadata and extra map flags are represented.
