# Research: sources/linux/tools/arch/x86/lib/x86-opcode-map.txt

## Purpose
This file is the declarative x86 opcode database consumed by the x86 instruction-attribute generator. It records one-byte, escaped, group, AVX, EVEX, XOP, and prefix-sensitive opcode forms in a compact text syntax so generated decoder tables can be updated from data instead of C code.

## Important APIs/Data Structures
The important structure is the file format itself: `Table`, `Referrer`, `AVXcode`, `XOPcode`, `GrpTable`, opcode rows, group rows, and `EndTable`. Opcode rows map hex opcode bytes to mnemonics, operands, and superscript attributes. Escape rows create named secondary tables. Group rows map ModRM `reg` slots to instruction variants.

Operand tokens such as `Eb`, `Gv`, `Ib`, `Jz`, `M`, `Sw`, and `Ob` are semantic inputs for `gen-insn-attr-x86.awk`, which converts them into immediate, ModRM, memory-offset, and prefix flags. Superscripts such as `(Prefix)`, `(i64)`, `(o64)`, `(d64)`, `(66)`, `(F3)`, `(v)`, `(ev)`, `(es)`, `(xop)`, `(REX2)`, and `(!REX2)` carry decoder attributes.

## Control Flow
The file has no runtime flow; its order is parser flow. A primary `Table` starts the opcode map, escape rows name later tables, and each later table resolves a referenced escape or vector opcode class. Group definitions are referenced from opcode rows such as `Grp1` and later expanded into separate group tables.

## Dependencies
The syntax depends on the AWK generator recognizing table headers, opcode indices, group names, operand-token classes, and superscript regexes. It also depends on Linux x86 decoder constants generated elsewhere, such as `INAT_*` table sizes and flags.

## Integration Points
The direct integration point is `sources/linux/tools/arch/x86/tools/gen-insn-attr-x86.awk`, normally run as `awk -f gen-insn-attr-x86.awk x86-opcode-map.txt > inat-tables.c`. Generated tables are used by the x86 instruction decoder code in tools/kernel-adjacent builds.

## Risks
The file is dense and parser-sensitive. A typo in an operand token can become a generator error, while a wrong superscript can silently change instruction decoding. Table names and escape references must match exactly after whitespace removal. Prefix-specific variants share opcode slots, so bad ordering or missing variant markers can collapse distinct encodings.

## Test/Build Signals
Successful generation of `inat-tables.c` is the primary build signal. Useful checks include running the generator, compiling users of the generated instruction attributes, and exercising x86 instruction decoder tests that cover escaped opcodes, ModRM groups, vector prefixes, REX2, immediates, and 64-bit-only/invalid forms.
