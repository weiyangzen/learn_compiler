# Research: sources/llvm-project/clang/test/Sema/aarch64-fmv-streaming.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fmv-streaming.c`
Purpose: tests function multiversioning together with SME streaming calling conventions. Important families are `ok_arm_streaming`, `ok_arm_streaming_compatible`, `ok_no_streaming`, and `bad_mixed_streaming`, built from `target_clones`, `target_version`, and `__arm_streaming` / `__arm_streaming_compatible` / `__arm_locally_streaming`. Role: proves all versions of an FMV function must share the same streaming calling convention; callers exercise ordinary, streaming, and streaming-compatible contexts.
