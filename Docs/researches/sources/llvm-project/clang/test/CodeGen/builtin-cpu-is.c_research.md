# Research: sources/llvm-project/clang/test/CodeGen/builtin-cpu-is.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-cpu-is.c`
Purpose: checks x86 `__builtin_cpu_is` lowering against the runtime-populated `@__cpu_model` structure. Functions like `intel`, `amd`, `atom`, `barcelona`, and `nehalem` inspect different struct words/offsets and compare against expected vendor/family/model IDs. Integration role: maps user-facing CPU names to exact runtime model encodings. Risk/study note: some names hit vendor field 0, some family field offset 4, some model field offset 8.
