# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_insformat.h

## Purpose

This header defines the binary instruction layouts and opcode constants for the AIC7xxx sequencer program emitted by `aicasm`. It is the bridge between parser-level instruction semantics and the four-byte firmware words written to generated C output.

## Important APIs/Data Structures

The file defines six bitfield structs: `ins_format1` for 8-bit ALU logic operations, `ins_format2` for shift/rotate operations, `ins_format3` for 8-bit branch control operations, `ins_format4` for 16-bit ALU operations, `ins_format5` for 16-bit branch operations, and `ins_format6` for far branch operations. Each format has explicit little-endian and big-endian bitfield ordering.

`union ins_formats` overlays all formats with raw bytes and a 32-bit integer. `struct instruction` wraps that union with source line number, optional forward patch label, and queue links. Opcode constants define OR, AND, XOR, ADD, ADC, ROL, BMOV, MVI16, near branches, pseudo shift/rotate ops, 16-bit ops, far branch ops, and CMPXCHG.

## Control Flow

The header has no executable control flow. Runtime construction occurs in `aicasm_gram.y`, where `format_1_instr()`, `format_2_instr()`, and `format_3_instr()` fill the corresponding union members. Later, `aicasm.c` emits the `bytes[]` view in endian-adjusted order.

## Dependencies

The header includes `<asm/byteorder.h>` to determine bitfield layout through `__LITTLE_ENDIAN`. It depends on queue macros being available before `struct instruction` queue links are used by including sources. The opcode values are consumed by the grammar and generated output code.

## Integration Points

`aicasm.c` uses `struct instruction` for the sequencer program queue and output. `aicasm_gram.y` uses the format structs and opcode constants while encoding parsed mnemonics. Any consumer of generated sequencer byte arrays depends on these layouts matching the hardware sequencer's instruction format.

## Risks

C bitfield layout is compiler- and endian-sensitive; the header handles byte order but still assumes the compiler's bitfield packing matches expectations. Only formats 1 through 3 are actively used in the current grammar; 16-bit and far formats are defined but not fully enabled in the shown parser. Misencoded opcode constants or bit widths would generate firmware that may assemble cleanly but fail on hardware.

## Test/Build Signals

Build signals include successful compilation on little-endian and big-endian hosts. Functional signals include generated instruction bytes matching known-good sequencer output, correct source listing byte order, correct branch address fields after back-patching, and correct parity-bit marking for downloaded constants.
