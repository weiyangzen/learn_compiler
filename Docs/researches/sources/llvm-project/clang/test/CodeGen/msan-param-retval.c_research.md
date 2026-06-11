# Research: sources/llvm-project/clang/test/CodeGen/msan-param-retval.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msan-param-retval.c`
Purpose: tests MemorySanitizer interaction with param/retval instrumentation and `noundef`. `bar`, `foo`, and `noret` are compiled under variants of `-fsanitize-memory-param-retval` and eager checks; checks distinguish use of `__msan_param_tls`/`__msan_retval_tls` versus plain `noundef`. Integration role is sanitizer IR signature policy; risk is duplicated or missing shadow handling.
