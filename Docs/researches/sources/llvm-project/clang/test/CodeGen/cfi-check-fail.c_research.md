# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-fail.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail.c`
- Purpose: baseline O0 test for generated `__cfi_check_fail` and `__cfi_check` when several cross-DSO CFI sanitizers are enabled with mixed trap/recover behavior.
- Important symbols/configuration: `cfi-icall`, `cfi-nvcall`, `cfi-vcall`, `cfi-unrelated-cast`, `cfi-derived-cast`; trap for some kinds, recover for others.
- Dependencies/integration: verifies the kind-dispatch sequence inside `__cfi_check_fail`, including `llvm.type.test` against `"all-vtables"`, `llvm.ubsantrap`, and `__ubsan_handle_cfi_check_fail{,_abort}`.
- Risks/study notes: because it is O0, the test exposes the unoptimized alloca/load structure and is useful as the readable reference before comparing against the merged O3 variants.
