# Research: sources/linux/arch/x86/lib/inat.c

## Purpose
Provides lookup functions over the generated x86 instruction attribute tables used by the decoder stack.

## Important APIs/Data Structures
- Includes generated `inat-tables.c`.
- Public helpers include `inat_get_opcode_attribute()`, `inat_get_last_prefix_id()`, `inat_get_escape_attribute()`, `inat_get_group_attribute()`, `inat_get_avx_attribute()`, and `inat_get_xop_attribute()`.
- Core data structures are the generated primary, escape, group, AVX, and XOP tables.

## Control Flow
- Each helper indexes the appropriate table family, optionally resolves prefix-specific variants, and returns an `insn_attr_t`.
- Group/escape lookups first derive a table ID from the attribute bits, then refine by ModRM or prefix selector.
- Invalid or unsupported table combinations return zero.

## Dependencies
- Includes only `asm/insn.h` directly, but depends heavily on the generated `inat-tables.c` file and its opcode-map-derived arrays.

## Integration Points
- `insn.c` and `insn-eval.c` use these helpers to decode prefixes, opcode maps, ModRM groups, and VEX/XOP forms.
- Generated from the Makefile rule tied to `x86-opcode-map.txt`.

## Risks
- Table/data mismatch with decoder expectations would break instruction decoding globally.
- The code is small, but correctness depends almost entirely on generated data integrity and attribute encoding conventions.

## Test/Build Signals
- Build depends on successful generation of `inat-tables.c`.
- Decoder correctness across many instruction forms is the practical runtime validation.
