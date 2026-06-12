# Research: sources/linux/arch/s390/tools/gen_opcode_table.c

## Purpose
Parses the s390 opcode description table and emits initializer data structures for the in-kernel
disassembler.

## Important APIs/Data Structures
Important structures are `struct insn_type`, `struct insn`, `struct insn_group`, `struct
insn_format`, and `struct gen_opcode`. The main routines are `insn_format_to_type()`,
`read_instructions()`, `print_formats()`, `print_long_insn()`, `add_to_group()`,
`print_opcode_table()`, `print_opcode_table_offsets()`, and `main()`.

## Control Flow
The program reads triplets of opcode, mnemonic, and format from stdin, assigns each instruction to
one of several opcode-fragment layout types, uppercases long names for enum generation, sorts the
collected instructions in different ways, groups them by opcode-byte fragment, and prints the enums
plus table initializers consumed by the disassembler. The code makes several passes over the in-
memory instruction list rather than generating output in a single stream.

## Dependencies
Depends on the host C library and on the exact input schema supplied by `opcodes.txt`. It also
encodes s390 instruction-format knowledge directly in `insn_type_table[]`, which is effectively part
of the parser grammar.

## Integration Points
Integration is build-time with `dis-defs.h`: the Makefile pipes `opcodes.txt` into this host tool,
and the generated output becomes the kernel disassembler’s lookup metadata. That means parser and
input table must evolve together whenever new instruction formats arrive.

## Risks
Risks are mostly data-model drift and grouping mistakes. Unknown formats abort the program, which is
good for visibility, but subtle sorting or grouping bugs would produce a valid header with incorrect
disassembly output.

## Test/Build Signals
Build signals are strong because the tool is wired directly into generated-header production. There
are no unit tests in the file; successful regeneration and correct disassembly behavior are the
practical checks.
