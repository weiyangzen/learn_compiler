# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-nommx.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-nommx.c`
Purpose: Show that disabling MMX changes 64-bit vector ABI, while SSE2 vectors still use SSE registers. Important symbols/config: `i32v2` in `a`, `i32v4` in `b`; features `-mmx +sse2`. Dependencies/integration: signature checks only: 8-byte vector coerced to `i64`, 16-byte vector remains `<4 x i32>`. Risks/study notes: focused ABI guard for feature-dependent vector classification.
