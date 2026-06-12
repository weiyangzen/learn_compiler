# Research: sources/linux/arch/x86/lib/x86-opcode-map.txt

## Purpose
Defines a declarative x86 opcode map, including one-byte, two-byte, and grouped opcode tables, plus prefix and AVX/EVEX/XOP annotation rules. This is data rather than executable code.

## Important APIs/Data Structures
The important "API" is the file format documented in the prologue: `Table`, `Referrer`, `AVXcode`, opcode rows, `GrpTable`, and superscript annotations such as `(66)`, `(F3)`, `(ev)`, and `(!REX2)`. The substantive data structures are the named opcode tables and group tables represented as textual records.

## Control Flow
There is no runtime control flow in the file itself. Conceptually, consumers parse the header-defined grammar, then resolve opcode bytes through table references and group entries to derive mnemonics, operands, and prefix-dependent variants.

## Dependencies
This file is self-describing and does not include code headers. Its real dependency is on whatever parser or generator consumes the table format; that consumer is not part of the listed subset, so that integration is inferred from the filename and documented structure.

## Integration Points
The comments and layout strongly suggest use by x86 instruction-decoding tooling or table generators inside the kernel build. Integration with decoders is inferential here because no parser is present in the allowed source subset.

## Risks
Because the file is a large authoritative map, small textual mistakes can misdecode many instructions. Prefix annotations are especially high risk: an incorrect EVEX/VEX/REX2 note can silently skew disassembly or decode logic across large opcode ranges.

## Test/Build Signals
There are no local tests. The main signal is the rigid grammar documented at the top, which implies automated consumers expect syntactic stability; parser or decoder failures would be the practical validation point.
