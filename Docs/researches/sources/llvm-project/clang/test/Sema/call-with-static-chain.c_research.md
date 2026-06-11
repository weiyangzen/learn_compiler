# Research: sources/llvm-project/clang/test/Sema/call-with-static-chain.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/call-with-static-chain.c`
Purpose: semantic validation for `__builtin_call_with_static_chain`. It requires the first argument to be a non-member non-block non-builtin call expression and the second to be a pointer type. Integration role: specialized builtin argument-shape checking. Study note: this builtin is unusual because the first operand is validated syntactically as a call expression, not just typed semantically.
