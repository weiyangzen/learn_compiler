# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm64.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm64.c`
AArch64 counterpart covering hints/barriers, prefetch/range-prefetch encodings, bit reverse, system register access, `cls`, `jcvt`, `rndr/rndrrs`, and `trap`, across Linux/Windows and `arm64_32`. Important study points are the packed immediate encoding for `range_prefetch_x`, Windows-vs-Linux width differences for `unsigned long`, and target-feature-gated builtins like `rand` and `v8.5a`.
