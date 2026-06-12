# Research: sources/llvm-project/lld/test/ELF/hexagon-shared.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: When -Bsymbolic is specified calls to locally resolvables should not generate a plt. Calls to hidden_symbols should not trigger a plt.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.data`.
- Notable symbols/labels: `_start`, `hidden_symbol`, `foo`, `var`, `pvar`.
- Relocation or modifier cues: `R_HEX_PLT_B22_PCREL`, `@PLT`, `R_HEX_B15_PCREL_X`, `R_HEX_B9_PCREL_X`, `R_HEX_GOT_11_X`, `R_HEX_GOT_32_6_X`, `@PCREL`, `@GOT`, `R_HEX_GOT_16_X`, `R_HEX_32`, `@object`, `@plt`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -mno-fixup -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %S/Inputs/hexagon-shared.s -o %t2.o`; `ld.lld -shared %t2.o -soname so -o %t3.so`; `ld.lld -shared %t.o %t3.so -o %t4.so`; `... (6 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- Expected outcomes include check prefixes: PLT, TEXT, GOT, RELO, SYMBOLIC.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- external/input fixtures `hexagon-shared.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 10 RUN line(s), 0 CHECK-related line(s), and 114 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
