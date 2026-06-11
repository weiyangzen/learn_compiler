# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-dwarf.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-dwarf.c`
Purpose: 64-bit analogue of `ppc32-dwarf.c`, validating DWARF register-size table initialization and SP column.

Important symbols/configuration: Same builtin pair; checks expect 8-byte sizing for many entries that were 4-byte on PPC32, plus 16-byte vector-related slots.

Dependencies: Builtin lowering and target register metadata.

Integration role: Protects unwinder/debug ABI expectations for ppc64.

Risks: Long literal-store sequence is brittle but intentional. `PPC64` suffix lines capture extra 64-bit-only register slots.

Study notes: Comparing this with the 32-bit file is useful for seeing which DWARF registers grow with word size and which remain fixed-width.
