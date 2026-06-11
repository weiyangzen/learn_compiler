# Research: sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv.c`
Purpose: validates RISC-V `target_clones` emission into weak ifuncs, alias helpers, clone functions, resolver priority order, and target-feature attribute strings. Key symbols are `foo1`..`foo9`, `bar`, `__riscv_feature_bits`, and the `.resolver` bodies that test feature masks for `m`, `zbb`, `zba`, `v`, `zvkt`, and priorities. Integration role is RISC-V FMV ABI/codegen; risk is high because resolver ordering and exact target-feature strings are tightly asserted.
