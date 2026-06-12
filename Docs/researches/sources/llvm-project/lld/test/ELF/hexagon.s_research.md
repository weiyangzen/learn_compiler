# Research: sources/llvm-project/lld/test/ELF/hexagon.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: Note: 131584 == 0x20200 R_HEX_B15_PCREL R_HEX_B32_PCREL_X

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: scripted text address placement, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `b_1000000`, `b_1000400`, `b_1004000`, `b_1010000`, `b_1800000`.
- Notable symbols/labels: `r1`, `r_hex_32`.
- Relocation or modifier cues: `R_HEX_32_6_X`, `R_HEX_12_X`, `R_HEX_B15_PCREL`, `R_HEX_B32_PCREL_X`, `R_HEX_B15_PCREL_X`, `R_HEX_B22_PCREL`, `R_HEX_B22_PCREL_X`, `R_HEX_6_X`, `@pcrel`, `R_HEX_HI16`, `R_HEX_LO16`, `R_HEX_8_X`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %S/Inputs/hexagon.s -o %t1.o`; `ld.lld %t.o %t1.o -o %t --Ttext=0x200b4 --section-start=b_1000000=0x1000000 \`; `--section-start=b_1000400=0x1000400 --section-start=b_1004000=0x1004000 \`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- Expected outcomes include check prefixes: REL.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- external/input fixtures `hexagon.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 57 CHECK-related line(s), and 262 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
