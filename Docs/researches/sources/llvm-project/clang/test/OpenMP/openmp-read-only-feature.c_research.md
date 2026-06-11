# Research: sources/llvm-project/clang/test/OpenMP/openmp-read-only-feature.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp-read-only-feature.c`
- Purpose: ensures read-only target feature flags produce a warning instead of mutating target capability state.
- Key configuration: AMDGPU target device compile, once with plain verify and once with `-target-feature -image-insts` piped to `FileCheck`.
- Important symbols: a trivial `begin declare variant` region is enough to force OpenMP device parsing; main check is the warning text for `-image-insts`.
- Dependencies/integration: tests target feature parsing in OpenMP device mode, not directive semantics.
- Risks/study notes: very narrow but ABI-relevant because silent feature mutation would affect codegen assumptions.
