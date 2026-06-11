# Research: sources/llvm-project/clang/test/Sema/attr-target-riscv.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-riscv.c`
Purpose: RISC-V-specific parsing/validation for `target("arch=...")`. Key cases cover redefinition across `rv64g` vs `rv64gc` and malformed feature spellings like `arch=+notafeature`, `arch=+zba,zbb`, `arch=zba`. Integration role: ensures the RISC-V target parser rejects unsupported feature syntax by warning-and-ignoring rather than silently accepting; study note: this file is about attribute-string normalization/validation, not successful multiversion dispatch.
