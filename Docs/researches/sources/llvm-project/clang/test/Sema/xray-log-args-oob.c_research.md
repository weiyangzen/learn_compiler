# Research: sources/llvm-project/clang/test/Sema/xray-log-args-oob.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/xray-log-args-oob.c`
GNU-attribute C test for `xray_log_args`: functions accept the attribute, structs warn, and zero/negative/out-of-range counts error. The important invariant is that the argument count must be a positive in-range integer.
