# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp.c`
Purpose: checks that `envp` entries are tainted in an uncontrolled environment and that propagation through `strncpy`/`strncat` leads to a `system(cmd)` warning. Important detail is note chaining from taint origin in `envp` through destination buffers. Integration role: exercises special handling of `main` environment parameters in plain C signature form. Risk is failure to seed taint for indirect environment strings.
