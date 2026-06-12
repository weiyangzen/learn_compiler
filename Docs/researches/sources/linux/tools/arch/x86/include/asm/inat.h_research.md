# Research: sources/linux/tools/arch/x86/include/asm/inat.h

## Purpose
`inat.h` defines the compact attribute encoding used by the x86 instruction decoder. It describes prefixes, escapes, opcode groups, immediates, ModRM requirements, VEX/EVEX/XOP acceptance, REX2 variants, and invalid 64-bit encodings.

## Important APIs/Data Structures
- `insn_attr_t` bit fields store prefix ID, escape ID, group ID, immediate size, and boolean flags.
- `INAT_*` constants define prefix classes, immediate classes, segment IDs, and attribute masks.
- `inat_get_opcode_attribute()`, `inat_get_escape_attribute()`, `inat_get_group_attribute()`, `inat_get_avx_attribute()`, and `inat_get_xop_attribute()` are the table lookup API.
- Inline predicates such as `inat_has_modrm()`, `inat_has_immediate()`, `inat_must_vex()`, and `inat_is_invalid64()` hide bit-layout details.

## Control Flow
The file contributes inline classifier functions. Runtime decoding calls the table API to fetch an attribute, then branches through the predicates to decide whether to consume prefixes, escapes, ModRM, SIB, displacement, moffset, or immediates.

## Dependencies
- Includes `inat_types.h` for `insn_attr_t` and byte/value typedefs.
- Implemented by `sources/linux/tools/arch/x86/lib/inat.c`.
- The concrete tables are generated into `inat-tables.c` from the x86 opcode map.

## Integration Points
- `insn.h` and `insn.c` use the predicates as the decoder grammar.
- Opcode-map generation must encode attributes according to these mask and offset definitions.
- Tool copies must stay compatible with kernel-side instruction decoding.

## Risks
- Direct bitmask use outside this header is fragile because comments explicitly say internal bits are unstable.
- Any mismatch between generated tables and bit-layout constants corrupts decode decisions.
- New prefix forms such as EVEX or REX2 require coordinated changes across table generation, `inat.h`, and `insn.c`.

## Test/Build Signals
- Build requires all inline predicates to compile against generated `inat-tables.c`.
- Decoder tests should cover legacy prefixes, escaped opcodes, groups, VEX, EVEX, XOP, REX2, immediates, and invalid 64-bit cases.
- Attribute-table regeneration diffs are an important signal when opcode-map semantics change.
