# Research: sources/linux/arch/powerpc/xmon/ppc.h

## Purpose
This header imports the PowerPC opcode/operand description model used by xmon's disassembly support. It does not execute logic itself; it defines the metadata schema that lets a disassembler map instruction words to mnemonics, operand layouts, and macro expansions.

## Important APIs/data structures
`struct powerpc_opcode` is the central instruction descriptor: mnemonic, opcode bits, disassembler mask, CPU capability flags, deprecation flags, and up to eight operand selectors. `struct powerpc_operand` describes operand bit masks, shifts, inserters/extractors, and semantic flags. `struct powerpc_macro` models pseudo-instructions expanded into one or more real encodings. Exported tables include `powerpc_opcodes[]`, `vle_opcodes[]`, `powerpc_operands[]`, and `powerpc_macros[]`.

## Control flow
There is no runtime control flow in this file. Consumers use the tables and macros such as `PPC_OP()`, `VLE_OP()`, and operand flag bits to drive decode and formatting decisions.

## Dependencies
The header assumes `uint64_t` is available and depends on external opcode/operand/macro table definitions supplied elsewhere. It encodes many ISA feature bits, including classic POWER/PowerPC variants, BookE, VLE, VSX, and newer POWER generations.

## Integration points
xmon includes this through its disassembly path, so `print_insn_powerpc()` and related decoder code can classify instruction words, decide which forms are legal on a given CPU, and format operands correctly.

## Risks
The file is metadata-heavy and easy to misuse if a consumer assumes one flag set maps directly to a single CPU generation. The ISA flag space is also wide, so stale table entries or incorrect flag combinations can silently produce wrong disassembly rather than obvious crashes.

## Test/build signals
Build success mainly means C consumers can compile against the structs, flags, and extern declarations. Useful validation signals are successful xmon disassembly output and any build/link failures when opcode table providers drift from these declarations.
