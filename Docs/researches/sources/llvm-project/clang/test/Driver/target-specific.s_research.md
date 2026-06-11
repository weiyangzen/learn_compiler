# Research: sources/llvm-project/clang/test/Driver/target-specific.s

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/target-specific.s`
Purpose: ensures target-specific compile-only options (`-faddrsig`, `-mbranch-protection=standard`) produce warnings, not errors, when unused, including assembly and external-assembler cases. Integration role is diagnostics quality for options that do not apply to the final tool phase. Risk: warning/error policy shifts can break scripts and are worth pinning down.
