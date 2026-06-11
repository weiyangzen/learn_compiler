# Research: sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv.c`
Purpose: validates RISC-V `target_version` multiversioning with separate definitions instead of clone lists, including default version selection and priority ordering. Key symbols are `foo1`..`foo7`, `bar`, and the generated `.resolver` functions over `__riscv_feature_bits`. Integration role is the RISC-V alternate FMV spelling; study note is that priority ordering is encoded in resolver branch order, not only in metadata.
