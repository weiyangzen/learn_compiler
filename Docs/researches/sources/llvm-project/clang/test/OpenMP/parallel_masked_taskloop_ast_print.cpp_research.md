# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_ast_print.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_ast_print.cpp`
Purpose: AST-printer coverage for `parallel masked taskloop`, including `taskgroup`, `task_reduction`, `if(taskloop: ...)`, `if(parallel: ...)`, `untied`, `priority`, `grainsize`, `num_tasks`, `collapse`, `nogroup`, `reduction(task, ...)`, and `filter`. Key symbols are templated `tmain`, static `a`, and the nested loop bodies containing `cancel taskgroup` and `cancellation point taskgroup`; `CHECK` lines enforce pretty-printed canonical clause ordering and syntax. Integration role: printer/serialization regression rather than lowering; risk is formatting and clause-normalization drift.
