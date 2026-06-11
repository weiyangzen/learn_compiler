# Research: sources/llvm-project/clang/test/CodeGenCXX/float16-declarations.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/float16-declarations.cpp`

- Purpose: analogous declaration/use coverage for `_Float16` on AArch64, including globals, arrays, class members, templates, locals, and conversions.
- Important symbols/config: namespace/file globals, `C1`, template `func1t`, specialization `S1<_Float16>`, and conversion cases to `float`, `double`, and `long double`.
- Dependencies/integration: tests `_Float16` lowering as `half`, mangling as `DF16_`, constant rounding, memcpy of aggregates containing half, and FP extension conversions.
- Risks/study notes: conversion rounding is visible in checks; the test is also a reminder that `_Float16` constants often round at parse/semantic time.
