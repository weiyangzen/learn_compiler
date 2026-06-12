# Research: sources/llvm-project/lld/test/ELF/hexagon-tls-gd-plt-direct.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # This test verifies that a GD_PLT relocation on a TLS variable does not # create a spurious R_HEX_JMP_SLOT for that variable — only # __tls_get_addr should get a PLT entry.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: section garbage collection, shared object linking, ELF metadata inspection.
- Notable sections/directives: `.tdata`.
- Notable symbols/labels: `_start`, `foo`.
- Relocation or modifier cues: `R_HEX_JMP_SLOT`, `R_HEX_DTPMOD_32`, `R_HEX_DTPREL_32`, `@function`, `@PCREL`, `@GDGOT`, `@GDPLT`, `@progbits`, `@object`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `ld.lld -shared %t.o --gc-sections -o %t.so`; `llvm-readobj -r %t.so | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 7 CHECK-related line(s), and 31 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
