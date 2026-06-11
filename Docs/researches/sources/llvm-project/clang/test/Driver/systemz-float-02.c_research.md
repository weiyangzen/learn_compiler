# Research: sources/llvm-project/clang/test/Driver/systemz-float-02.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/systemz-float-02.c`
Purpose: codegen-level proof that `-msoft-float` on SystemZ changes generated assembly, not just cc1 flags. The functions `fun0` and `fun1` ensure no FP/vector registers appear and soft-float helper/libcall lowering occurs (`__adddf3@PLT`); integration role is end-to-end confirmation of the driver option’s backend effect. Risk: target assembly patterns can evolve, so this is stronger but more brittle than `-###` tests.
