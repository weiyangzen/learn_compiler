# Research: sources/llvm-project/clang/test/Driver/stack-protector-guard.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/stack-protector-guard.c`
Purpose: exhaustive validation of stack-protector guard mode options across x86, Arm, AArch64, RISC-V, and PowerPC. Important knobs are `-mstack-protector-guard={tls,global,sysreg}`, `-reg=...`, `-offset=...`, `-symbol=...`, plus target-specific allowed register sets and missing-offset diagnostics; integration role is architecture-specific option validation and cc1 forwarding. Risk: one of the denser validation matrices in the driver; backend-supported register lists must stay synchronized.
