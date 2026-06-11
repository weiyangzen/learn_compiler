# Research: sources/llvm-project/clang/test/CodeGen/arm-acle-coproc.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-acle-coproc.c`
Purpose: preprocessor-level availability matrix for Arm ACLE coprocessor intrinsics across ARM/Thumb architecture versions. Important symbols/config: functions invoking `__arm_cdp`, `ldc`, `mcr`, `mrrc`, etc., many `RUN` triples, and checks for builtin macro expansions being present or absent; integration is header/frontend gating of ACLE builtins by architecture. Risks/study notes: this is about availability, not codegen; architecture-version tables must stay synchronized with ACLE expectations.
