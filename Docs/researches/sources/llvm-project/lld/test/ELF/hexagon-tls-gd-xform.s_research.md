# Research: sources/llvm-project/lld/test/ELF/hexagon-tls-gd-xform.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Make sure __tls_get_addr is not present unless there is a GDPLT relocation. # Looking at the above check, 0x10210+0x20078 must equal the entry for #  __tls_get_addr, 0x30288

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `@function`, `@gdplt`, `@plt`, `R_HEX_JMP_SLOT`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -defsym GDPLT=1 -triple=hexagon-unknown-elf %s -o %t.o`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %s -o %t1.o`; `ld.lld -shared %t.o -o %t.so`; `ld.lld -shared %t1.o -o %t1.so`; `... (6 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: CHECK_GDPLT; relocation table shape is verified.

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
- Contains 10 RUN line(s), 7 CHECK-related line(s), and 46 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
