# Research: sources/llvm-project/clang/test/Sema/const-eval-64.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/const-eval-64.c`
Purpose: tiny LP64 constant-folding regression for pointer arithmetic/casts in array bounds on `x86_64-linux`. It expects “folded” warnings rather than failures.
Important symbols/config: macro `EVAL_EXPR` and two expressions involving `((char*)-1LL) + 1`. Integration role: protects 64-bit constant evaluator behavior around pointer-as-integer folding. Risks/study notes: target width is essential; this test exists because 64-bit semantics can differ from the generic case.
