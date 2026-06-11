# Research: sources/llvm-project/clang/test/AST/ast-dump-arm-attr.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-arm-attr.c`
Purpose: checks AST printing for target-specific ARM attributes in C and across PCH. `Test` is declared with `__attribute__((interrupt))`, and `CmseTest` tests `cmse_nonsecure_call` only under `thumbv8m.base-none-eabi -mcmse`. Integration is attribute parsing/serialization with target gating; risk is target-option sensitivity.
