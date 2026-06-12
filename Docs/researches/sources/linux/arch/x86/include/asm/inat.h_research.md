# Research: sources/linux/arch/x86/include/asm/inat.h

## Purpose
Defines the x86 instruction-attribute table format and the accessor helpers used by the instruction decoder to classify prefixes, groups, escape maps, and operand/address-size modifiers.

## Important APIs/Data Structures
- Exported or inline routines: `inat_get_opcode_attribute`, `inat_get_last_prefix_id`
- Important macros/constants: `_ASM_X86_INAT_H`, `INAT_OPCODE_TABLE_SIZE`, `INAT_GROUP_TABLE_SIZE`, `INAT_PFX_OPNDSZ`, `INAT_PFX_REPE`, `INAT_PFX_REPNE`, `INAT_PFX_LOCK`, `INAT_PFX_CS`, `INAT_PFX_DS`, `INAT_PFX_ES`, `INAT_PFX_FS`, `INAT_PFX_GS` (plus 58 more in the file)

## Control Flow
Decoder code indexes opcode/group tables, reads prefix attributes, and uses the inline helpers here to interpret the resulting `insn_attr_t` flags.

## Dependencies
- Direct includes: `<asm/inat_types.h> /* __ignore_sync_check__ */`.
- Build signal from the file itself: approximately 266 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
A core dependency of x86 instruction decoding, kprobes, text patching, emulation helpers, and any code that reasons about instruction structure in a compact table-driven way.

## Risks
Instruction attribute tables are dense and derived from ISA encoding rules. A single wrong bitfield can mis-decode classes of instructions and cascade into patching or emulation failures.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
