# Research: sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis-with-array-bounds.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis-with-array-bounds.c`
Purpose: verifies that HWASan stack instrumentation cooperates with array-bounds sanitizer analysis and skips redundant access checks when stack-safety info is enabled. Symbols are `f`, `foo`, and `bar`; checks compare presence of `llvm.hwasan.check.memaccess.shortgranules` under `-hwasan-use-stack-safety=true/false`. Dependencies are AArch64 HWASan, array-bounds sanitizer, optimization, and stack-safety analysis. Integration role is performance/correctness tuning for sanitizer interplay.
