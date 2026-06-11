# Research: sources/llvm-project/clang/test/Driver/freebsd-mips-as.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/freebsd-mips-as.c`
Assembler-argument test for FreeBSD MIPS targets under `-no-integrated-as`, including default ISA/ABI/endian selection, PIC/PIE `-KPIC`, `-march` aliases, `-mabi=n32`, and `-G0`. It is binary-tooling relevant because it validates exact external assembler invocation syntax.
