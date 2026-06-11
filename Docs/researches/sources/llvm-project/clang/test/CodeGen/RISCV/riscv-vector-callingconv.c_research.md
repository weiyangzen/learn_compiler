# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv.c`
- Purpose: semantic diagnostics for misuse of `riscv_vector_cc` and `riscv_vls_cc` attributes in C23 mode.
- Important symbols/config: covers invalid attachment to variables, forbidden arguments on `riscv_vector_cc`, invalid range/non-power-of-two arguments on `riscv_vls_cc`, and mismatched redeclarations.
- Dependencies: no headers needed; `-verify` checks warnings/errors.
- Integration role: guards frontend attribute parsing and redeclaration consistency rules before codegen.
- Risks: diagnostic text is exact and duplicated across GNU/C23 attribute spellings.
- Study notes: default `riscv_vls_cc` is treated as `riscv_vls_cc(128)` for redeclaration diagnostics.
