# Research: sources/linux/tools/objtool/arch/x86/orc.c

## Purpose

`orc.c` translates x86 objtool CFI state into x86 ORC unwind table entries, writes the entries and their IP relocations, and formats ORC records for dump mode.

## Important APIs and Data Structures

- `init_orc_entry()` maps `struct cfi_state` to `struct orc_entry`.
- `write_orc_entry()` stores ORC entries, byte-swaps offset fields when needed, and creates text relocations for instruction pointers.
- `orc_print_dump()` prints type, SP, BP, and signal data.
- Supported CFA bases include AX, DX, SP, BP, DI, R10, R13, SP indirect, and BP indirect.

## Control Flow

`init_orc_entry()` clears the ORC entry, handles absent or undefined CFI, converts unwind hint type into ORC type, copies signal state, maps CFA base to ORC SP register encoding, and maps saved BP state. Unsupported CFI bases produce instruction-scoped errors.

`write_orc_entry()` copies the entry into the ORC data section, byte-swaps `sp_offset` and `bp_offset` through `bswap_if_needed()`, and initializes the `.orc_unwind_ip` relocation for the instruction.

## Dependencies

The file depends on x86 ORC register constants, generic objtool CFI structures, unwind hint types from `linux/objtool_types.h`, and ELF relocation creation helpers.

## Integration Points

The generic ORC generator calls this file after branch validation has assigned CFI states to instructions. x86 unwind hint decoding in `arch/x86/decode.c` must accept the same ORC register set that this file writes. `orc_dump()` uses `orc_print_dump()` for human-readable output.

## Risks

Unsupported CFA bases or BP save locations stop ORC generation. Endianness conversion must match how the ORC sections are later consumed. The mapping intentionally records BP but not all general saved registers; changing unwinder expectations requires coordinated changes here.

## Test and Build Signals

Signals include valid `.orc_unwind` and `.orc_unwind_ip` sections for x86 builds, successful `--dump=orc` output, no unknown CFA/BP diagnostics for supported stack patterns, and correct byte order in generated offset fields.
