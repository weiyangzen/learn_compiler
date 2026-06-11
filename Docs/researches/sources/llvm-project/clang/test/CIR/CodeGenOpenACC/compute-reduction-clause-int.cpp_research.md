# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.cpp

Source group: `group-005079-2f0bdec50ca2`
Grouped report: `Docs/researches/groups/group-005079-2f0bdec50ca2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.cpp`

Purpose: C++ companion regression test for the same OpenACC CIR reduction lowering, exercised through `template<typename T> void acc_compute()` instantiated by `uses()` with `T = int`. It checks that templated C++ source still produces the same CIR reduction recipes.

Important symbols/configuration:
- `acc_compute<T>()` declares `T someVar; T someVarArr[5];`; `uses()` forces instantiation with `int`.
- Final `FileCheck` anchors on mangled function name `@_Z11acc_compute`.
- Scalar recipe checks are effectively identical to the C file once `T=int`.
- Array init checks are more explicit in this file: whole-array identities are often matched as `#cir.zero` or `#cir.const_array<[...]>`, rather than the looser `cir.const` patterns used in the C test.
- Bounded array-section cases again validate `!acc.data_bounds_ty` plumbing and elementwise loops.

Dependencies:
- Same CIR/OpenACC/FileCheck stack as the C test.
- C++ template instantiation and name mangling are part of what is being exercised.

Integration role:
- Confirms C++ template instantiation does not perturb OpenACC reduction recipe generation for instantiated `int`.
- Adds stronger expectations for array constant materialization:
  zero arrays, all-ones arrays, all-`INT_MIN`, all-`INT_MAX`.
- Validates the same logical reduction lowering (`land`/`lor`) in templated C++ context.

Risks:
- More coupled than the C version to exact constant-emission form; a legitimate change from `#cir.const_array` to another constant representation would require updates.
- Coverage is still only for `T=int`; this is a template test structurally, but not a multi-type test.
- Some checks include location-bearing IR text like `loc(#loc12)`, which can be especially fragile if location printing changes.

Study notes:
- Compare this file against the C test to see what behavior is language-agnostic versus template-specific.
- `uses()` is the key trigger for emission; without instantiation, the checks would not have a concrete CIR target.
- The stronger array-constant checks make this file the better reference if you want to understand the exact CIR constant forms chosen for reduction identities in C++ mode.
