# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-intrinsics-imm.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-intrinsics-imm.c`
Purpose: Diagnostic test that many X86 intrinsics and builtins require constant immediate operands. Important symbols/config: dozens of `check_*` wrappers, each expecting `must be a constant integer` or similar errors, with features enabled for f16c/avx/sse4a/aes/xop/avx2/tbm. Dependencies/integration: `<x86intrin.h>` with `__MM_MALLOC_H` suppressed; uses `-verify` only, no IR. Risks/study notes: broad but shallow; valuable index of immediate-constrained APIs and the exact builtin names producing diagnostics.
