# Research: sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics-header-warning.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics-header-warning.c`
Purpose: diagnostic test for legacy Microsoft-style ARM intrinsics used without the proper header. Calls such as `__dmb`, `__dsb`, `__yield`, and `__sev` must trigger implicit-declaration warnings plus notes recommending `<arm_acle.h>`. Integration role is developer-facing diagnostic quality; risk is warning text or header suggestion drift.
