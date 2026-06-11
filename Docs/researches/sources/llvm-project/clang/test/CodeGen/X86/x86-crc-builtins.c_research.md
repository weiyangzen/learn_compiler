# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-crc-builtins.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-crc-builtins.c`
Purpose: Ensure CRC32 intrinsics map to the correct SSE4.2/X86 LLVM intrinsics across 32/64-bit forms. Important symbols/config: `__crc32b/w/d/q` and `_mm_crc32_u8/u16/u32/u64`; gated 64-bit cases under `__x86_64__`; features `+sse4.2` or `+crc32`. Dependencies/integration: `<x86intrin.h>`; checks `llvm.x86.sse42.crc32.*`. Risks/study notes: alias coverage is strong, but there are no constexpr or negative-feature tests.
