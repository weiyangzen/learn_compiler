# Research: sources/llvm-project/clang/test/CodeGen/arm64-former-microsoft-intrinsics-header-warning.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-former-microsoft-intrinsics-header-warning.c`
Purpose: diagnostic-only test for legacy Microsoft ARM64 intrinsic spellings used without headers. Symbols are the undeclared calls `__dmb`, `__dsb`, `__isb`, `__yield`, `__wfe`, `__wfi`, `__sev`, `__sevl`; configuration varies by Windows/Linux/Darwin and `-fms-compatibility`. There are no codegen dependencies; it checks warning and note text suggesting `<arm_acle.h>`. Integration role: guards user-facing compatibility diagnostics for former-MS spellings. Risk/study note: wording is intentionally brittle because the exact header hint is what the test is asserting.
