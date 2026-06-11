# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchDeadRegisterDefinitions.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchDeadRegisterDefinitions.cpp`
Late machine-function pass that rewrites dead virtual GPR defs on memory/side-effecting instructions to the architectural zero register `R0`. The pass only touches non-tied, dead, virtual register defs whose target register class contains `R0`, and it updates `LiveIntervals` by removing the dead interval before replacing the operand. Integration role is backend cleanup/optimization; risks are conservative scope and analysis sensitivity, since it intentionally skips many instruction forms and depends on deadness/tie information being accurate.
