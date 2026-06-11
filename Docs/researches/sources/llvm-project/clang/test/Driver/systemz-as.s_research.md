# Research: sources/llvm-project/clang/test/Driver/systemz-as.s

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/systemz-as.s`
Purpose: verifies SystemZ defaults to the integrated assembler and that external-assembler mode forwards a default `-march=z10`. Important outputs are `-cc1as -target-cpu z10` vs no `-cc1as` plus `-march=z10`; integration role is assembler selection and default CPU policy. Risk: default CPU changes would require synchronized updates.
