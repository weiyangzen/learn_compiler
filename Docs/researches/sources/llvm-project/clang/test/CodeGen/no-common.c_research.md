# Research: sources/llvm-project/clang/test/CodeGen/no-common.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-common.c`
Purpose: verifies default/common symbol emission under `-fcommon`, `-fno-common`, and per-declaration `common` / `nocommon` attributes.  
Important symbols/configuration: globals `x`, `ABC`, `y`; `CHECK-COMMON` vs `CHECK-DEFAULT`.  
Dependencies/integration: tests frontend global storage-class decisions before IR generation.  
Risks/study notes: simple ABI-facing test; changes often reflect toolchain-default policy shifts rather than deep CodeGen bugs.
