# Research: sources/linux/drivers/acpi/acpica/psopinfo.c

## Purpose
`psopinfo.c` is the lookup layer on top of the master AML opcode table. It translates raw one-byte or extended two-byte AML opcodes into `struct acpi_opcode_info` pointers, exposes human-readable opcode names, and returns compact argument-count information for opcode-type classes.

## Important APIs/Data Structures
- `acpi_ps_get_opcode_info()` is the primary exported lookup routine.
- `acpi_ps_get_opcode_name()` returns a printable opcode name when disassembler or debug support is built in.
- `acpi_ps_get_argument_count()` maps opcode type classes to a fixed argument count using `acpi_gbl_argument_count[]`.
- `acpi_gbl_short_op_index[256]` and `acpi_gbl_long_op_index[NUM_EXTENDED_OPCODE]` are the direct opcode-to-master-table index maps.

## Control Flow
- `acpi_ps_get_opcode_info()` first distinguishes simple 8-bit opcodes from extended opcodes. Valid simple opcodes index through `acpi_gbl_short_op_index`; valid extended opcodes index through `acpi_gbl_long_op_index`.
- If the opcode is unknown or invalid, the function optionally prints a debug name for special raw-data pseudo-opcodes and always falls back to the `_UNK` entry in the master opcode table.
- `acpi_ps_get_opcode_name()` simply resolves the descriptor and returns its `name` field, or a fixed fallback string when debug/disassembler support is absent.
- `acpi_ps_get_argument_count()` is intentionally tiny: it returns a count only for known executable opcode-type classes and zero otherwise.

## Dependencies
- Includes `acparser.h`, `acopcode.h`, and `amlcode.h`.
- Depends directly on `acpi_gbl_aml_op_info` from `psopcode.c` and on opcode constants such as `AML_EXTENDED_OPCODE`, `MAX_EXTENDED_OPCODE`, and pseudo-op markers.
- Under debug/disassembler builds it also pulls in `asldefine.h` to label raw-data pseudo-opcodes.

## Integration Points
- This file is called by parser creation/completion code, parse-tree walkers, disassembler output, and any component that needs opcode metadata.
- The index tables are the bridge between wire-level AML bytes and the larger table-driven parser design.

## Risks
- Incorrect short/long index entries will redirect valid opcodes to the wrong metadata without any type-safety protection.
- Unknown-opcode fallback keeps parsing infrastructure robust, but it can also defer diagnosis by treating metadata failure as “unknown opcode” rather than crashing immediately.
- Build-time conditionals change `acpi_ps_get_opcode_name()` behavior, so diagnostics differ across kernel, disassembler, and compiler-oriented builds.

## Test/Build Signals
- The dedicated mapping tables are a strong signal that ACPICA values fast opcode lookup in parser hot paths.
- Debug builds provide visibility into unknown opcodes and raw-data pseudo-opcodes.
- No self-tests are embedded; confidence comes from broad AML parsing/disassembly coverage and table consistency with `psopcode.c`.
