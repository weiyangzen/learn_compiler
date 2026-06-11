# Research: sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv-invalid.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv-invalid.c`
Purpose: negative OS gating test for RISC-V `target_version`, mirroring the `target_clones` invalid test. Symbols are `foo` and `bar`, but the key behavior is the Linux-only error. Integration is frontend policy validation.
