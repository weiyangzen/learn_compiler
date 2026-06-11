# Research: sources/llvm-project/clang/test/CodeGen/AArch64/inlineasm-ios.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/inlineasm-ios.c`
- Purpose: verifies that top-level assembler text is preserved correctly for the iOS AArch64 target during assembly emission.
- Important symbols/configuration: file-scope `asm(...)` block defines `_restartable_function`, local label `1:`, backward branch `b 1b`, and exit label `LExit_restartable_function`.
- Dependencies: `REQUIRES: aarch64-registered-target`; run line uses `%clang_cc1 -triple arm64-apple-ios -S`; checked with textual assembly `FileCheck`.
- Integration role: exercises Clang’s passthrough of raw assembler on Darwin/AArch64, including symbol naming, alignment, and local label handling.
- Risks: target-assembler formatting differences can break exact assembly checks even if semantics are unchanged.
- Study notes: unlike most files here, this is not an IR test; it checks final assembly text, so it is closer to driver/frontend integration with the integrated assembler syntax.
