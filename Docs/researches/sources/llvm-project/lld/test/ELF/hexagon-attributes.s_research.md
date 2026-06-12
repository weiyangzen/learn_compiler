# Research: sources/llvm-project/lld/test/ELF/hexagon-attributes.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: HDR:      Name                Type               Address  Off    Size   ES Flg Lk Inf Al HDR:      .hexagon.attributes HEXAGON_ATTRIBUTES 00000000 {{.*}} {{.*}} 00     0   0  1{{$}} HDR:      Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: ELF metadata inspection, multi-input lit fixture generation.
- Notable sections/directives: `.hexagon.attributes`.
- Notable symbols/labels: `.Lbegin`, `.Lend`, `.Lbegin1`, `.Lend1`, `.Lbegin2`, `.Lend2`, `.Lbegin3`, `.Lend3`.
- Relocation or modifier cues: `@0x70000003`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf a.s -o a.o`; `ld.lld -e 0 a.o -o out 2>&1 | count 0`; `llvm-readelf -S -l --arch-specific out | FileCheck %s --check-prefixes=HDR,CHECK`; `... (11 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-readelf`, `count`.
- Expected outcomes include check prefixes: HDR, CHECK, CHECK2, CHECK3.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `split-file`, `FileCheck`, `count`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 15 RUN line(s), 71 CHECK-related line(s), and 150 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-readelf`, `count`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
