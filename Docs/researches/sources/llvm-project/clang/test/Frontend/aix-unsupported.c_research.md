# Research: sources/llvm-project/clang/test/Frontend/aix-unsupported.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/aix-unsupported.c`
Purpose: ensures unsupported AIX struct-return flags are rejected on 32/64-bit PowerPC AIX triples. Symbols/config: `-maix-struct-return`, `-msvr4-struct-return`. Deps/integration: driver/cc1 option validation. Risks/study: target-specific unsupported-option handling.
