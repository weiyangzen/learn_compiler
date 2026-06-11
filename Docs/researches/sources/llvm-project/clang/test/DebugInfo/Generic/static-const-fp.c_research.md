# Research: sources/llvm-project/clang/test/DebugInfo/Generic/static-const-fp.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/static-const-fp.c`
Purpose: validates referenced static floating-point constants are emitted as constant-value debug expressions when representable, with long-double target-size exceptions. Important symbols are `hVal`, `fVal`, `dVal`, `ldVal`, and target-specific `CHECK-LDlg/CHECK-LDsm`. Integration is constant folding into `DIGlobalVariableExpression` by FP bit pattern; risk is target FP format/size dependence.
