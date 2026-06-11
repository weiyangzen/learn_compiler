# Research: sources/llvm-project/clang/test/CodeGen/named_reg_global.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/named_reg_global.c`
Purpose: tests global register variables bound to `sp`/`rsp`. `current_stack_pointer` and `p4TH` must lower to `llvm.read_register`/`llvm.write_register` plus named-register metadata instead of real globals. Integration role is global register var support; risk is accidental storage emission or wrong metadata naming.
