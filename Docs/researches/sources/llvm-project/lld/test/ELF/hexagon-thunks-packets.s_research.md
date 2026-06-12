# Research: sources/llvm-project/lld/test/ELF/hexagon-thunks-packets.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Packets with pc-relative relocations are more interesting because # the offset must be relative to the start of the source, destination # packets and not necessarily the instruction word containing the jump/call.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: PIE linking, disassembly or raw section inspection.
- Notable sections/directives: `.text.foo`.
- Notable symbols/labels: `myfn_b`, `main`, `myfn_a`.
- Relocation or modifier cues: `@function`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=hexagon-unknown-linux-musl %s -o %t.o`; `ld.lld %t.o -o %t`; `llvm-objdump -d %t 2>&1 | \`; `FileCheck --check-prefixes=CHECK-NONPIC,CHECK %s`; `... (5 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-objdump`.
- Expected outcomes include check prefixes: CHECK-NONPIC, CHECK, CHECK-PIC; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-linux-musl`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 9 RUN line(s), 59 CHECK-related line(s), and 126 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
