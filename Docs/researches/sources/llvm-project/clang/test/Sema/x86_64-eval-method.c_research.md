# Research: sources/llvm-project/clang/test/Sema/x86_64-eval-method.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86_64-eval-method.c`
The x86_64 counterpart to the 32-bit FP-eval test: it checks that `#pragma clang fp eval_method(source)` warns when SSE is disabled on `x86_64-linux-gnu`. Only `add2` matters; integration role is target-feature validation for strict floating-point evaluation mode.
