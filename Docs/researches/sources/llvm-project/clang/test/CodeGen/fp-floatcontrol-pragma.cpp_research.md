# Research: sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-pragma.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-pragma.cpp`
Purpose: comprehensive regression suite for `#pragma float_control`, `#pragma clang fp eval_method(...)`, and `#pragma STDC FENV_ACCESS`, spanning exception behavior, precision/fast-math, namespaces, templates, lambdas, and evaluation-width changes. Important symbols include `fp_precise_*`, `fff`, `check_precise`, `test_OperatorCall`, `mySub*`, `Div*`, and `main`; run lines cover multiple preprocessor modes (`EXCEPT`, `FENV_ON`, `NF128`) and targets. Dependencies are strict-floating-point mode, constrained intrinsics, fast-math flags, `__FLT_EVAL_METHOD__`, and target-specific extended precision (`x86_fp80`, AIX fallback). Integration role is high-value front-end coverage for FP option stacks and AST-to-IR metadata; risks are scope-stack bugs, template/lambda state capture mistakes, constant-folding when FENV should block it, and target-specific eval-method mismatches.
