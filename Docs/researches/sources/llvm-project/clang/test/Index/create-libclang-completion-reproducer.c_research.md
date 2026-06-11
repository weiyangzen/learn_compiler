# Research: sources/llvm-project/clang/test/Index/create-libclang-completion-reproducer.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/create-libclang-completion-reproducer.c`
Purpose: verifies libclang emits a completion reproducer bundle when `CINDEXTEST_INVOCATION_EMISSION_PATH` is set. Study note: it checks reproducer metadata (`libclang.operation: complete`, invocation args, captured files) and that the temporary invocation file is removed after `%clang -cc1gen-reproducer` consumes it.
