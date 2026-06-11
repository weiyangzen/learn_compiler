# Research: sources/llvm-project/clang/test/CodeGen/attr-function-return.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-function-return.c`
Purpose: exercises the C spelling of `function_return` under many global `-mfunction-return=` modes and synthetic-function producers like gcov, ASan, and TSan. Key symbols are the many `keep`/`thunk-extern` functions, redeclaration cases like `change_def*`, and checks for `fn_ret_thunk_extern` in attribute groups. Integration role is broad coverage of attribute precedence, redeclaration merging, and default policy inheritance; risks are high because it depends on exact IR attribute presence across instrumentation-generated functions.
