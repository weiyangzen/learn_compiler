# Research: sources/llvm-project/lld/test/ELF/hexagon-duplex-relocs.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Test R_HEX_8_X relocation on duplex instructions (SA1_addi). # findMaskR8() must use the duplex mask 0x03f00000 when parse bits [15:14] # are zero.  Pair a non-duplex form with a duplex form using the same symbol

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable symbols/labels: `_start`, `target`.
- Relocation or modifier cues: `R_HEX_8_X`, `R_HEX_6_X`, `R_HEX_TPREL_11_X`, `R_HEX_GOT_16_X`, `@function`, `R_HEX_16_X`, `R_HEX_32_6_X`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `llvm-readobj -r %t.o | FileCheck --check-prefix=RELOC %s`; `ld.lld %t.o -o %t`; `llvm-objdump -d --no-show-raw-insn --print-imm-hex %t | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: RELOC.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 4 CHECK-related line(s), and 40 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
