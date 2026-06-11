# Research: sources/llvm-project/clang/test/Driver/tocdata-cc1.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/tocdata-cc1.c`
Purpose: simple check that `-mtocdata` is forwarded to cc1 on AIX across 32/64-bit and codemodels. Integration role is preserving the option independent of other AIX knobs like `-mcmodel=medium|large`. Risk: small.
