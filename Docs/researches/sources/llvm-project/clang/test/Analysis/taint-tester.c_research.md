# Research: sources/llvm-project/clang/test/Analysis/taint-tester.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-tester.c`
Purpose: debug checker corpus for `debug.TaintTest`, which emits raw “tainted” warnings on expressions rather than domain-specific sink diagnostics. It covers arithmetic, casts, pointer dereference, struct fields, getenv/stdin/fscanf/getline, standard converters like `atoi`, builtin overflow helpers, and a few known limitations/FIXMEs. Integration role: low-level taint propagation validation independent of GenericTaintChecker’s higher-level sink policies. Risks include incomplete field tainting, symbolic index handling gaps, and incorrect taint invalidation across calls.
