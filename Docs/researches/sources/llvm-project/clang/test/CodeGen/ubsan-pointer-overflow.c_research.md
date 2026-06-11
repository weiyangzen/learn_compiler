# Research: sources/llvm-project/clang/test/CodeGen/ubsan-pointer-overflow.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-pointer-overflow.c`
Purpose: validates pointer-overflow instrumentation on array, VLA, pointer-array, struct, and function-pointer arithmetic. Symbols `fixed_len_array`, `variable_len_array`, `pointer_array*`, `struct_index`, `function_pointer_arith`, and `dont_emit_checks_for_no_op_GEPs` cover both positive and negative cases; risk is width/sign handling on index math and over-instrumenting no-op GEPs.
