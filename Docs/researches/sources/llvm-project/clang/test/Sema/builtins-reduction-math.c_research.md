# Research: sources/llvm-project/clang/test/Sema/builtins-reduction-math.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-reduction-math.c`
Purpose: semantic coverage for reduction builtins like `__builtin_reduce_max/min/add/mul/xor/or/and` and floating reductions such as `__builtin_reduce_assoc_fadd` and `__builtin_reduce_in_order_fadd`. Important symbols are the vector typedefs and one test per builtin family checking vector-only requirements, integer-vs-float restrictions, arity, and result typing. Integration role: this is the reduction counterpart to `builtins-elementwise-math.c`. Study note: the distinction between generic vector reductions and floating-only reductions is the main rule set to remember.
