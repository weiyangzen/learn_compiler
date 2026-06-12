# Research: sources/linux/tools/arch/x86/tools/gen-insn-attr-x86.awk

## Purpose
This AWK script converts `x86-opcode-map.txt` into C instruction-attribute tables. The generated data describes opcode tables, escape tables, group tables, last-prefix variants, AVX/EVEX/XOP variants, immediates, ModRM use, REX/REX2 constraints, and 64-bit mode attributes.

## Important APIs/Data Structures
The script builds associative arrays for current table contents (`table`, `lptable1`, `lptable2`, `lptable3`) and global table references (`etable`, `gtable`, `atable`, `xoptable`). Escape, group, AVX, and XOP IDs are allocated through `geid`, `ggid`, `gaid`, and `gxopid`. `imm_flag` maps operand tokens to `INAT_MAKE_IMM(...)` or `INAT_MOFFSET`. `prefix_num` maps prefix mnemonics to `INAT_PFX_*` constants.

## Control Flow
`BEGIN` validates AWK formatting behavior, initializes regexes and flag maps, then clears per-table state. Header rules recognize `Table`, `Referrer`, `AVXcode`, `XOPcode`, and `GrpTable` and select a generated C table name. Opcode-row rules parse escape rows or instruction variants, convert operands into flags, attach group/escape/prefix/vector attributes, and store each result in the base or prefix-specific table. `EndTable` emits the current C table arrays and records them in the global lookup arrays. `END` emits lookup tables for escapes, groups, AVX, and XOP.

## Dependencies
Inputs must follow the exact opcode-map grammar. Output depends on C macros such as `INAT_MAKE_ESCAPE`, `INAT_MAKE_GROUP`, `INAT_MAKE_IMM`, `INAT_MODRM`, and table-size constants. The script expects a working AWK with sane `sprintf("%x", 0)` behavior.

## Integration Points
The script is paired directly with `sources/linux/tools/arch/x86/lib/x86-opcode-map.txt`. Generated `inat-tables.c` feeds the x86 instruction decoder used by tools and kernel-related consumers.

## Risks
The script exits on semantic errors, but not every wrong attribute is syntactically invalid. Unknown immediate operands fail early, yet misclassified ModRM or prefix behavior may compile into incorrect decoder metadata. Last-prefix and vector variants are especially sensitive because several instruction variants share the same opcode index.

## Test/Build Signals
Key signals are successful generation, compilation of the generated tables, and decoder tests over normal, escaped, grouped, prefix-specific, VEX/EVEX/XOP, and REX2 opcode encodings. Generator stderr should be monitored for semantic errors.
