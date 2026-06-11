# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-fail-nomerge.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail-nomerge.c`
- Purpose: compares merged vs non-merged CFI failure paths under optimization for multiple CFI sanitizers.
- Important symbols/configuration: uses `-fsanitize=cfi-icall,cfi-nvcall,cfi-vcall,cfi-unrelated-cast,cfi-derived-cast`, traps for some kinds, and optional `-fsanitize-merge`; comments note `clang_cc1` defaults differ from the driver.
- Dependencies/integration: checks `caller`, synthesized `__cfi_check_fail`, and `__cfi_check` bodies, especially whether trap blocks are shared or duplicated and whether `nomerge` appears on noreturn trap calls.
- Risks/study notes: this is a structural IR test, heavily dependent on O3 simplification; the key study point is how merge mode changes CFG shape and helper call attributes without changing the high-level decision table over failure kinds.
