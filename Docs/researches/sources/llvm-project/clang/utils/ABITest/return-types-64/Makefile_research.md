# Research: sources/llvm-project/clang/utils/ABITest/return-types-64/Makefile

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/return-types-64/Makefile`
Purpose: same as the 32-bit variant but for 64-bit return-type ABI testing.
Important configuration: `-m64` for all compilers plus `TESTARGS += --max-args 0`.
Integration role: one quadrant of the ABI comparison matrix.
Study notes/risk: same dependency on the shared common makefile.
