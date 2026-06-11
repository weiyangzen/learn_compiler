# Research: sources/llvm-project/clang/test/CodeGen/mult-alt-x86.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mult-alt-x86.c`
Purpose: x86-specific companion constraint matrix. It covers register-class constraints (`R`, `q`, `a`, `b`, etc.), SSE/x87 classes (`x`, `y`), and x86 immediate classes (`I`-`N`, `G`, `C`, `e`, `Z`) in single and multi-alternative forms. Integration role is x86 constraint lowering; risk is wrong register-class mapping or broken alternative ordering.
