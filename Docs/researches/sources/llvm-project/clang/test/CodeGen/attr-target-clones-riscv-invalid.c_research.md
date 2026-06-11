# Research: sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv-invalid.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv-invalid.c`
Purpose: ensures RISC-V `target_clones` rejects unsupported OS targets, emitting the “only supported on Linux” error. The only code symbols are `foo` and `bar`; the real configuration is `-triple riscv64 -target-feature +i`. Integration is frontend gating rather than IR structure; low complexity.
