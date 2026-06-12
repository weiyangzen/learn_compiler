# Research: sources/linux/tools/arch/x86/lib/inat.c

## Purpose
`inat.c` implements x86 instruction attribute lookup routines over generated opcode tables.

## Important APIs/Data Structures
- Includes generated `inat-tables.c`, which defines primary, escape, group, AVX, and XOP attribute tables.
- `inat_get_opcode_attribute()` returns the primary table entry for one opcode byte.
- `inat_get_last_prefix_id()` maps a byte to a last-prefix ID.
- `inat_get_escape_attribute()` follows escape tables and prefix variants.
- `inat_get_group_attribute()` selects a group entry using the ModRM reg field.
- `inat_get_avx_attribute()` and `inat_get_xop_attribute()` decode VEX/EVEX/XOP map-specific tables.

## Control Flow
Each lookup validates the requested table or map, falls back to zero or common group attributes when absent, and applies prefix-variant selection only when the base table entry indicates variants. Group lookup indexes by `X86_MODRM_REG(modrm)` and ORs common attributes back into the selected entry.

## Dependencies
- Includes `../include/asm/insn.h` for attribute types and ModRM/VEX helpers.
- Depends on generated `inat-tables.c` being present and matching `inat.h` bit layout.
- Uses table dimensions and prefix IDs defined in `inat.h`.

## Integration Points
- `insn.c` calls these functions during each decode stage.
- Opcode-map generation feeds this implementation through `inat-tables.c`.
- Tools that need instruction decode link this file with `insn.c`.

## Risks
- Missing or stale generated tables make decoder results wrong even if code compiles.
- Invalid VEX or XOP map values return zero attributes, which callers must treat as decode failure where appropriate.
- Group common attribute composition must stay aligned with `INAT_GRP_MASK` semantics.

## Test/Build Signals
- Build requires `inat-tables.c` in the same library directory.
- Decoder tests should validate representative primary, escaped, grouped, VEX, EVEX, and XOP instructions.
- Regenerating tables from `x86-opcode-map.txt` should produce compatible table names and dimensions.
