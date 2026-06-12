# Research: sources/llvm-project/lld/test/ELF/hexagon-thunks.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: PIE linking, linker script placement, disassembly or raw section inspection, multi-input lit fixture generation.
- Notable sections/directives: `.text_low`, `.text_high`.
- Notable symbols/labels: `main`, `myfn`.
- Relocation or modifier cues: `@function`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %t/a.s -o %t/a.o`; `ld.lld -T %t/lds %t/a.o -o %t/a`; `llvm-objdump -d --no-show-raw-insn %t/a 2>&1 | \`; `... (6 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-objdump`.
- Expected outcomes include check prefixes: CHECK-NONPIC, CHECK, CHECK-PIC; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `split-file`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 10 RUN line(s), 15 CHECK-related line(s), and 51 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
