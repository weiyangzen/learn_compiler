# Research: sources/llvm-project/clang/test/OpenMP/declare_target_constexpr_codegen.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_constexpr_codegen.cpp`
- Purpose: device codegen test that `declare target` preserves `constexpr`/`static constexpr` constants and keeps them live on target via compiler-used references.
- Important symbols/config: class `A::pi`, file-scope `anotherPi`, checks for constant globals plus `@llvm.compiler.used` references.
- Dependencies: device compilation with host IR file, constexpr emission rules, offload liveness handling.
- Integration role: ensures constant-only declare-target data is still emitted and retained for device use even without ordinary ODR references.
- Risks/study notes: narrow but important for constexpr-only symbols, which can otherwise be optimized away before offload metadata is fixed up.
