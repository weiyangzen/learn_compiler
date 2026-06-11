# Research: sources/llvm-project/clang/test/CodeGen/coverage-target-attr.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/coverage-target-attr.c`
- Purpose: verifies coverage support functions inherit target-specific attributes when compiling with AArch64 HWASan and tagged globals.
- Important symbols/configuration: checks internal coverage functions `__llvm_gcov_writeout`, `__llvm_gcov_reset`, `__llvm_gcov_init` and `hwasan.module_ctor`; expects `"target-cpu"="generic"` and `"+tagged-globals"`.
- Dependencies/integration/risk/study notes: integrates sanitizer instrumentation and gcov support with target attribute propagation; ABI-relevant because helper functions must be emitted with compatible target features.
