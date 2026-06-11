# Research: sources/llvm-project/clang/lib/Headers/cetintrin.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/cetintrin.h`
- Purpose: exposes CET shadow-stack intrinsics for incrementing, reading, restoring, and writing shadow stack state.
- Important symbols/configuration: requires `<immintrin.h>`; all functions use `target("shstk")`; 64-bit-only forms are guarded by `__x86_64__`; `_inc_ssp` and `_get_ssp` abstract over 32-bit vs 64-bit variants.
- Dependencies/integration: wrappers are thin over `__builtin_ia32_*` CET builtins; `_rdsspd_i32` and `_rdsspq_i64` use intentionally uninitialized temporaries with diagnostics suppressed because the builtin ignores the incoming value.
- Risks/study notes: these APIs directly manipulate protected execution state, so misuse is high impact; the uninitialized-local pattern is deliberate but non-obvious and worth remembering when auditing warnings or static analysis results.
