# Research: sources/llvm-project/clang/test/Driver/arm-thread-pointer.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-thread-pointer.c`
Purpose: tests `-mtp=<mode>` for ARM TLS register selection, including explicit hardware modes, `soft`, `auto`, unsupported hardware on M-profile/ARMv5, ARMv6K auto fallback, and assembler-mode relaxation. Important emitted symbols are `+read-tp-tpidrprw`, `+read-tp-tpidrurw`, and `+read-tp-tpidruro`; risk is architecture-specific gating logic and diagnostic text.
