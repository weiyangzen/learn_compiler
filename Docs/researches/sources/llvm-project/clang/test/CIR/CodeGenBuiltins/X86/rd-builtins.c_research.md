# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rd-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rd-builtins.c`
- Purpose: tests performance-counter and timestamp-read builtins: `_rdpmc`, `__rdtsc`, and `__builtin_ia32_rdtscp`.
- Key symbols/config: includes `<x86intrin.h>`; checks `llvm.x86.rdpmc`, `llvm.x86.rdtsc`, and `llvm.x86.rdtscp`. `rdtscp` returns a record/tuple containing TSC and AUX data, which the test splits and stores.
- Integration/risk/study notes: this file mixes direct scalar-return intrinsics with tuple-return lowering. `rdtscp` is the interesting path because it validates result decomposition and side-effect storage to the caller-provided AUX pointer.
