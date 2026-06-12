# Research: sources/llvm-project/lld/test/ELF/hexagon-tls-allocateaux-multiple.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Direct call to __tls_get_addr - this creates another path that may # try to allocate auxiliary data for the same symbol RELOC:      Section ({{.*}}) .rela.plt {

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, ELF metadata inspection, multi-input lit fixture generation.
- Notable sections/directives: `.tdata`.
- Notable symbols/labels: `_start`, `tls_var`, `other_func`.
- Relocation or modifier cues: `@function`, `@PCREL`, `@GDGOT`, `@GDPLT`, `@progbits`, `@object`, `R_HEX_JMP_SLOT`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf a.s -o a.o`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf b.s -o b.o`; `ld.lld -shared a.o b.o -o out.so`; `... (1 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include check prefixes: RELOC.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `split-file`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 5 RUN line(s), 0 CHECK-related line(s), and 36 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
