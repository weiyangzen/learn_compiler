# Research: sources/llvm-project/clang/test/Index/werror.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/werror.c`
Purpose: smoke test that `-Werror` still allows PCH writing both with and without an extra fatal overload conflict setup. `get_int_ptr(float *fp)` returns the wrong pointer type, and under `FATAL` two incompatible `fatal` declarations are added; `RUN` only builds a PCH with `-Werror` and `-DFATAL -Werror`. Study note: the interesting behavior is frontend/PCH tolerance under promoted diagnostics, not the local APIs.
