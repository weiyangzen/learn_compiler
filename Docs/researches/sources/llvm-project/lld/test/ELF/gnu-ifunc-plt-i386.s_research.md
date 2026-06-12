# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-plt-i386.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior. Source comments emphasize: / Check that the PLTRELSZ tag does not include the IRELATIVE relocations / Check that the IRELATIVE relocations are placed to the .rel.dyn section after / other regular relocations (e.g. GLOB_DAT).

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is i386.
- Specific exercised features: SYSV hash table selection, shared object linking, ELF metadata inspection, disassembly or raw section inspection, GNU ifunc symbol typing.
- Notable sections/directives: `.text`.
- Notable symbols/labels: `foo`, `bar`, `_start`.
- Relocation or modifier cues: `R_386_GLOB_DAT`, `R_386_IRELATIVE`, `R_386_JUMP_SLOT`, `@plt`, `@GOT`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686-pc-linux %S/Inputs/shared2-x86-64.s -o %t1.o`; `ld.lld %t1.o --shared --soname=t.so -o %t.so`; `llvm-mc -filetype=obj -triple=i686-pc-linux %s -o %t.o`; `ld.lld --hash-style=sysv %t.so %t.o -o %tout`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: DISASM, GOTPLT; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686-pc-linux`
- external/input fixtures `shared2-x86-64.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 13 CHECK-related line(s), and 98 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
