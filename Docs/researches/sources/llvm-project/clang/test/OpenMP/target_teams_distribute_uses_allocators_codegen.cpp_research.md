# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_uses_allocators_codegen.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_uses_allocators_codegen.cpp`
- Purpose: companion host-side codegen test for `uses_allocators(...)` on `target teams distribute` without `simd`.
- Important symbols/configuration: same allocator/trait declarations and same `foo()` shape as the simd variant. Main IR difference in checks is the `__tgt_target_kernel` launch mode arguments.
- Dependencies: same OpenMP offload/runtime hooks as the prior file.
- Integration role: verifies the non-simd combined construct still maps traits, creates/destroys dynamic allocators in the outlined target region, and uses the expected kernel-launch flags for `target teams distribute`.
- Risks: largely duplicated with the simd variant, so maintenance cost is duplication of ABI-sensitive checks. Small launch-parameter differences are easy to regress.
- Study notes: best read side-by-side with the simd file; the substantive behavior under test is the same allocator lifecycle, with only construct-specific launch lowering differing.
