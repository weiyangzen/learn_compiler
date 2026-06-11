# Research: sources/llvm-project/clang/test/CodeGen/sanitize-atomic-int-overflow.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-atomic-int-overflow.c`
Purpose: ensures unsigned-overflow sanitizer instrumentation for atomic increment/update uses cmpxchg retry loops correctly. Important symbol is `_Atomic(unsigned) atomic` and functions `cmpd_assign` and `inc`; checks focus on loop structure around `cmpxchg`, `extractvalue`, and retry branching. Dependencies are Apple x86_64 codegen with unsigned-overflow UBSan; integration role is correctness of sanitizer lowering for atomic compound operations, not just plain arithmetic. Risk/study notes: atomic sanitized operations must preserve lock-free semantics while still detecting overflow.
