# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse.c`
Purpose: Diagnostic guard that disabling SSE on x86_64 makes double return/use ABI-invalid. Important symbols/config: `f1`, `f2`, commented `pass_double`. Dependencies/integration: `-verify` with `-target-feature -sse -target-feature -sse2`; requires x86 registered target. Risks/study notes: documents frontend hard error rather than fallback lowering.
