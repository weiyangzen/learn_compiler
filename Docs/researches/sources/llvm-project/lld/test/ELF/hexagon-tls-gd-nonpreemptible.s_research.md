# Research: sources/llvm-project/lld/test/ELF/hexagon-tls-gd-nonpreemptible.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Prior to D77021 lld would error "relocation R_HEX_GD_PLT_B22_PCREL cannot refer to absolute symbol". # A PC-relative relocation referencing a non-preemptible absolute symbol (due to STT_TLS) is not representable in -pie/-shared mode. # For this case we will actually patch the symbol to the external __tls_get_addr which is preemptible.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, PIE linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.tdata`.
- Notable symbols/labels: `_start`, `a`.
- Relocation or modifier cues: `R_HEX_GD_PLT_B22_PCREL`, `@function`, `R_HEX_JMP_SLOT`, `R_HEX_B32_PCREL_X`, `R_HEX_6_PCREL_X`, `R_HEX_GD_GOT_32_6_X`, `R_HEX_GD_GOT_16_X`, `R_HEX_GD_PLT_B32_PCREL_X`, `R_HEX_GD_PLT_B22_PCREL_X`, `@PCREL`, `@GDGOT`, `@GDPLT`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `ld.lld -shared %t.o -o %t.so`; `llvm-readobj -r %t.so | FileCheck --check-prefix=RELOC %s`; `llvm-readobj -r %t.o | FileCheck --check-prefix=REL %s`; `... (1 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: RELOC, REL.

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
- Contains 5 RUN line(s), 8 CHECK-related line(s), and 50 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
