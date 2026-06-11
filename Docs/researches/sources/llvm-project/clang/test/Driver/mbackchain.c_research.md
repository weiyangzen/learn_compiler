# Research: sources/llvm-project/clang/test/Driver/mbackchain.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mbackchain.c`
Purpose: validates the s390x restriction that `-mpacked-stack` with `-mbackchain` is unsupported under hard-float, but permitted for the kernel-style soft-float build. Integration role: captures a target-specific invalid option combination. Risk: the supported exception is narrow and easy to regress.
