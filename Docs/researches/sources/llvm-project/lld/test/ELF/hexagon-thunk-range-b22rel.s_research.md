# Research: sources/llvm-project/lld/test/ELF/hexagon-thunk-range-b22rel.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Test thunk range scenarios for Hexagon R_HEX_B22_PCREL relocations. # R_HEX_B22_PCREL has a range of +/- 8MB (0x800000 bytes). # Target at maximum positive range (8MB - 4 bytes from _start)

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: disassembly or raw section inspection, multi-input lit fixture generation.
- Notable sections/directives: `.text_negative`.
- Notable symbols/labels: `_start`, `target_close`, `target_within_range_max`, `target_beyond_range`, `target_multiple_calls`, `target_within_range_min`, `target_beyond_range_min`.
- Relocation or modifier cues: `R_HEX_B22_PCREL`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf main.s -o main.o`; `ld.lld main.o -o test`; `llvm-objdump -d --no-show-raw-insn test | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-objdump`.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `split-file`, `FileCheck`, `count`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 34 CHECK-related line(s), and 115 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
