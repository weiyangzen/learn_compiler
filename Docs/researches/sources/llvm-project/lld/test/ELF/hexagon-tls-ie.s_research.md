# Research: sources/llvm-project/lld/test/ELF/hexagon-tls-ie.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # shared needs -z notext because of the R_HEX_IE_16/32_X(R_GOT) static # relocations # Test R_HEX_TPREL_11_X on duplex instructions with large TLS offset.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection, multi-input lit fixture generation.
- Notable sections/directives: `.tdata`, `.tbss`.
- Notable symbols/labels: `_start`, `a`, `b`, `c`, `d`, `e`.
- Relocation or modifier cues: `R_HEX_IE_16`, `R_GOT`, `R_HEX_TPREL_11_X`, `@function`, `R_HEX_IE_32_6_X`, `R_HEX_IE_16_X`, `@IE`, `R_HEX_IE_LO16`, `R_HEX_IE_HI16`, `R_HEX_IE_GOT_32_6_X`, `R_HEX_IE_GOT_16_X`, `@IEGOT`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t.dir && split-file %s %t.dir`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %t.dir/main.s -o %t.o`; `llvm-readobj -r %t.o | FileCheck -check-prefix=RELOC %s`; `ld.lld %t.o -o %t`; `... (12 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `split-file`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 16 RUN line(s), 7 CHECK-related line(s), and 112 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
