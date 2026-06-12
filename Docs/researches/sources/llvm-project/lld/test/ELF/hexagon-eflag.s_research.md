# Research: sources/llvm-project/lld/test/ELF/hexagon-eflag.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Verify that the largest arch in the input list is selected. # Verify the arch version when it cannot be inferred from inputs.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: ELF metadata inspection, archive extraction behavior.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -mv62 -triple=hexagon-unknown-elf %s -o %t`; `llvm-mc -filetype=obj -mv60 -triple=hexagon-unknown-elf %S/Inputs/hexagon.s -o %t2`; `ld.lld %t2 %t  -o %t3`; `llvm-readelf -h  %t3 | FileCheck %s`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`.
- Expected outcomes include check prefixes: CHECK-EMPTYARCHIVE.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- external/input fixtures `hexagon.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-ar`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 3 CHECK-related line(s), and 13 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
