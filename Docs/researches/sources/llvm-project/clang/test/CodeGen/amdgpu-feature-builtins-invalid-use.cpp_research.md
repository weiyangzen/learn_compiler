# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-feature-builtins-invalid-use.cpp

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-feature-builtins-invalid-use.cpp`
Purpose: negative semantic test for misuse of AMDGPU feature predicate builtins/types. Important symbols/config: non-constructible `__amdgpu_feature_predicate_t`, invalid implicit bool conversions, invalid invocations of `__builtin_amdgcn_processor_is`/`__builtin_amdgcn_is_invocable`, and rich diagnostic text; integration is frontend type system and builtin argument validation. Risks/study notes: the diagnostics explicitly discourage converting predicates to plain bool because that defeats deferred target guarding semantics.
