# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_messages.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_messages.cpp`
- Purpose: negative sema coverage for `declare variant` clause rules introduced in 5.1+/6.0, mainly `append_args` and `adjust_args`.
- Important symbols/config: checks missing `omp_interop_t`, incompatible variant signatures, virtual/member restrictions, varargs rejection, duplicate `adjust_args`, non-parameter references, bad `dispatch` context, duplicate `append_args`, invalid interop kinds, and C prototypes.
- Dependencies/integration: version-gated by `_OPENMP >= 202011`; covers both C and C++ and Windows C calling conventions.
- Risks/study notes: this is the main rulebook for dispatch-specific variant clauses; many diagnostics depend on type-adjusted signatures, so frontend type system changes can ripple here.
