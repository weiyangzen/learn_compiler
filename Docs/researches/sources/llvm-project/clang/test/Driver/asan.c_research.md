# Research: sources/llvm-project/clang/test/Driver/asan.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/asan.c`
Purpose: verifies that `-fsanitize=address`, `kernel-address`, `hwaddress`, and `kernel-hwaddress` inject the expected runtime hooks into emitted LLVM IR across optimization levels and LTO modes. Important symbols are `__asan_init`, `__asan_*load4_noabort`, `__hwasan_init`, and `__hwasan_tls`; integration role: sanitizer frontend instrumentation smoke test.
