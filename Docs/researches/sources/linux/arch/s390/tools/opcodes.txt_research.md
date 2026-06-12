# Research: sources/linux/arch/s390/tools/opcodes.txt

## Purpose
Acts as the canonical text table of s390 opcodes, mnemonic names, and instruction formats used to
generate in-kernel disassembler metadata.

## Important APIs/Data Structures
Each line is an input record of opcode fragment, mnemonic, and format token such as `RR_RR` or
`RRE_RR`. The data is consumed directly by `gen_opcode_table.c` rather than parsed through an
intermediate schema file.

## Control Flow
Control flow is purely data-driven: there is no executable logic in the file, but its line order and
contents feed a host generator that sorts and groups records into tables. The file therefore
participates in build output only when read by the generator.

## Dependencies
Depends on the parser expectations hardcoded in `gen_opcode_table.c`, including the number of
whitespace-separated fields and the instruction-format taxonomy. It is effectively a source database
rather than program code.

## Integration Points
Integration is at build time with the generated `dis-defs.h` header, and indirectly at runtime with
the kernel disassembler that consumes that header. Changing a line here changes the disassembler’s
understanding of the instruction set.

## Risks
Risks are data accuracy and format consistency. A typo in an opcode, mnemonic, or format token could
either abort header generation or, worse, produce subtly wrong disassembly tables if the token still
looks valid.

## Test/Build Signals
The main build/test signal is that `gen_opcode_table` can parse the file successfully and produce
stable output. There are no inline tests in the text file itself.
