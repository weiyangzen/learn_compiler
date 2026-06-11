# Research: sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis.c`
Purpose: base version of the previous test without array-bounds, checking whether stack-safety can eliminate stack-tag generation on a local buffer. The symbol is `main`; checks look for the absence/presence of `__hwasan_generate_tag` depending on analysis mode and optimization level. Dependencies are AArch64 HWASan, `-mllvm -hwasan-use-stack-safety`, and optimization-driven analysis enablement. Risk is missed optimization or unsafe elision of tags.
