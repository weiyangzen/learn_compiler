# Research: sources/llvm-project/clang/test/CodeGen/math-errno.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/math-errno.c`
Purpose: checks how `-fmath-errno`, `#pragma float_control`, fast-math, and `optnone` interact for `sqrtf`. `f1` under precise FP must remain a libcall, `f2` with `precise,off` can become `llvm.sqrt.f32` at optimization, and `f3` proves `optnone` preserves the libcall shape even under fast-math-like settings; the checks also watch emitted function attributes. Integration role: this file guards policy decisions in builtin expansion rather than numeric correctness. Study note: it clearly shows that errno semantics are suppressed by aggressive FP modes but also by frontend precision pragmas.
