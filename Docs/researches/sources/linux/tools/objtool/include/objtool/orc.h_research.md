# Research: sources/linux/tools/objtool/include/objtool/orc.h

## Purpose
Declares the ORC unwind generation and dump interfaces shared between objtool analysis and architecture-specific ORC encoding code.

## Important APIs/Data Structures
- `init_orc_entry(struct orc_entry *orc, struct cfi_state *cfi, struct instruction *insn)` converts CFI state to an ORC entry.
- `orc_print_dump()` formats ORC entries for dump output.
- `write_orc_entry()` writes an ORC entry and corresponding IP relocation/index data into ELF sections.

## Control Flow
`orc_gen.c` iterates checked instructions, calls `init_orc_entry()`, deduplicates entries, and calls `write_orc_entry()`. `orc_dump.c` reads existing sections and calls `orc_print_dump()`.

## Dependencies
Includes `objtool/check.h`, which brings in instruction and CFI types. Also requires architecture ORC type definitions in implementation files.

## Integration Points
Bridges generic objtool control-flow analysis with architecture ORC unwind format support.

## Risks
ORC correctness depends on CFI state accuracy and stable instruction offsets. Mismatched architecture definitions can produce incorrect unwind tables even if ELF sections are written successfully.

## Test/Build Signals
Signals include successful `.orc_unwind` and `.orc_unwind_ip` generation, `objtool orc dump` output, and kernel unwinder validation on generated objects.
