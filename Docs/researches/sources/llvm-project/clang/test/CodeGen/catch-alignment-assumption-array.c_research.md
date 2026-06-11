# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-array.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-array.c`
Purpose: checks lowering of `__builtin_assume_aligned` on a stack array decay and the optional UBSan alignment-assumption instrumentation. Important symbols/configuration: local `char str[] = ""`, `return __builtin_assume_aligned(str, 1)`, and multiple sanitize mode runs for recover/norecover/trap. Dependencies/integration: combines `llvm.assume` operand bundles with UBSan handlers `__ubsan_handle_alignment_assumption{,_abort}` or `llvm.ubsantrap`. Risks/study notes: because alignment is trivially satisfied here, the test is about instrumentation shape, not failing behavior.
