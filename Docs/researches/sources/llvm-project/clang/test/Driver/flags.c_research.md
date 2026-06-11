# Research: sources/llvm-project/clang/test/Driver/flags.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/flags.c`
Mixed driver regression test for several unrelated target flags: `-msoft-float`/`-mno-soft-float`, `-mno-implicit-float`, `-mkernel`, `-fclang-abi-compat=3.2`, RISC-V implicit-float disabling, and PPC64LE `-mno-red-zone`. Its integration role is broad driver-to-cc1 normalization (`-no-implicit-float`, `-disable-red-zone`), and risk is fragmentation: many behaviors are co-located, so failures can be noisy to localize.
