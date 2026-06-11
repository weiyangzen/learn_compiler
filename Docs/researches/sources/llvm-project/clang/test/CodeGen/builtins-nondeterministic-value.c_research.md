# Research: sources/llvm-project/clang/test/CodeGen/builtins-nondeterministic-value.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-nondeterministic-value.c`
- Purpose: checks lowering of `__builtin_nondeterministic_value` to frozen poison for scalars and vectors.
- Important setup: uses scalar types plus `ext_vector_type` aliases `float4` and `bool4`.
- Important symbols: `clang_nondet_i/f/d/b` return `freeze <type> poison`; boolean handling shows `_Bool` storage normalization through `zext` to `i8`. `clang_nondet_fv` and `clang_nondet_bv` check vector cases, including boolean-vector packing via `shufflevector` and bitcast.
- Dependencies/integration: targets Clang’s IR generation for nondeterministic values and LLVM’s `freeze` semantics, not target-specific lowering.
- Risks/study notes: the builtin intentionally ignores the input value except for type deduction and storage shape. The bool-vector case is the subtle one because IR has `<N x i1>` but memory uses packed bytes.
