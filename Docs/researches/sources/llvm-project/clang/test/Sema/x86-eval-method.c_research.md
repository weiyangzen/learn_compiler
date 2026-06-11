# Research: sources/llvm-project/clang/test/Sema/x86-eval-method.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86-eval-method.c`
Verifies `-ffp-eval-method=source` diagnostics on 32-bit Windows when SSE is unavailable, both via command-line flag and `#pragma clang fp eval_method(source)`. `add1` and `add2` are intentionally trivial; the integration point is front-end validation of strict FP config against target capabilities.
