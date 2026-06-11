# Research: sources/llvm-project/clang/utils/ABITest/single-args-64/Makefile

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/single-args-64/Makefile`
Purpose: 64-bit version of the single-argument ABI test configuration.
Important configuration: `-m64`, include of `../Makefile.test.common`, and `TESTARGS += --no-function-return --max-args 1`.
Integration role: final quadrant of the ABI matrix.
Study notes/risk: unlike the smaller sibling files, this one retains the usage comment block, but functional content is the same pattern.
