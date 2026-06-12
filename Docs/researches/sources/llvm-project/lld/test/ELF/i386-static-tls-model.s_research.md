# Research: sources/llvm-project/lld/test/ELF/i386-static-tls-model.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior.

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, ELF metadata inspection.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686-pc-linux %S/Inputs/i386-static-tls-model2.s -o %t.o`; `ld.lld %t.o -o %t2 -shared`; `llvm-readobj --dynamic-table %t2 | FileCheck %s`; `llvm-mc -filetype=obj -triple=i686-pc-linux %S/Inputs/i386-static-tls-model3.s -o %t.o`; `... (2 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86`
- target triples `i686-pc-linux`
- external/input fixtures `i386-static-tls-model2.s`, `i386-static-tls-model3.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 6 RUN line(s), 2 CHECK-related line(s), and 12 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
