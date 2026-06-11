# Research: sources/llvm-project/clang/test/Frontend/arm-branch-protection-lto.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/arm-branch-protection-lto.c`
Purpose: verifies branch-protection LLVM function attrs survive normal, LTO, and ThinLTO codegen. Symbols/config: `foo`, check prefixes `SIGN/BTE/ALL`. Deps/integration: frontend option lowering to IR attrs. Risks/study: LTO pipelines can accidentally drop module/function attributes.
