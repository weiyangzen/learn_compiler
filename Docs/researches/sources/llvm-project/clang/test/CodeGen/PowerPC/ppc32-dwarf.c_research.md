# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-dwarf.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-dwarf.c`
Purpose: Tests PowerPC32 lowering of DWARF builtins that initialize a register-size table and report the stack-pointer column.

Important symbols/configuration: `dwarf_reg_size_table[1024]`, `__builtin_init_dwarf_reg_size_table`, `__builtin_dwarf_sp_column`. Runs for AIX and generic PPC32.

Dependencies: Front-end builtin lowering only; no headers.

Integration role: Locks down emitted table contents for unwind/debug metadata support.

Risks: Very long sequential `store` checks are sensitive to target register-set layout changes. The `PPC32` suffix lines show architecture-specific tail entries.

Study notes: The table captures register widths by DWARF register number: many GPR/FPR entries are 4 or 8 bytes, then vector-related entries expand to 16-byte slots.
