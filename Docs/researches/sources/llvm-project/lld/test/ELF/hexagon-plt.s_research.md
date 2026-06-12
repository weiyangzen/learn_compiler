# Research: sources/llvm-project/lld/test/ELF/hexagon-plt.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: SEC: .plt PROGBITS {{0*}}00020040 # A canonical PLT has a non-zero st_value. bar and weak are called but their # addresses are not taken, so a canonical PLT is not necessary.

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable symbols/labels: `bar`, `_start`, `weak`, `foo`.
- Relocation or modifier cues: `@function`, `R_HEX_JMP_SLOT`, `@plt`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `echo '.globl bar, weak; .type bar,@function; .type weak,@function; bar: weak:' > %t1.s`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf %t1.s -o %t1.o`; `ld.lld -shared %t1.o -soname=t1.so -o %t1.so`; `llvm-mc -mno-fixup -filetype=obj -triple=hexagon-unknown-elf %s -o %t.o`; `... (5 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`.
- Expected outcomes include check prefixes: SEC, NM, RELOC, GOTPLT, DIS; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 9 RUN line(s), 0 CHECK-related line(s), and 104 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
