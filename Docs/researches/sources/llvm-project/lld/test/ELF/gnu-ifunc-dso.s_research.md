# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-dso.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior. Source comments emphasize: # Produce dynamic relocations (symbolic or GOT) for relocations to ifunc # defined in a DSO.

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, ELF metadata inspection.
- Notable sections/directives: `.data`.
- Relocation or modifier cues: `R_X86_64_GLOB_DAT`, `R_X86_64_64`, `@gotpcrel`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %S/Inputs/gnu-ifunc-dso.s -o %t1.o`; `ld.lld -shared %t1.o -soname=so -o %t1.so`; `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `ld.lld %t.o %t1.so -o %t`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86`
- target triples `x86_64`
- external/input fixtures `gnu-ifunc-dso.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 4 CHECK-related line(s), and 21 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
