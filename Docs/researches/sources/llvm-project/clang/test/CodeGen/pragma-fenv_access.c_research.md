# Research: sources/llvm-project/clang/test/CodeGen/pragma-fenv_access.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-fenv_access.c`
Purpose: very broad test for `#pragma STDC FENV_ACCESS`, `#pragma STDC FENV_ROUND`, `#pragma clang fp exceptions`, and `#pragma float_control(except, ...)`, checking constrained FP intrinsic emission, rounding metadata, and exception modes. Important symbols are `func_00`..`func_25`, plus vector typedefs and convertvector cases; dependencies are `-fexperimental-strict-floating-point`, optional `-frounding-math`, and MS pragma compatibility mode. Integration role: this is a key semantic contract suite for floating-point environment state propagation; risk is high due to many nested-scope mode transitions and exact intrinsic metadata expectations.
