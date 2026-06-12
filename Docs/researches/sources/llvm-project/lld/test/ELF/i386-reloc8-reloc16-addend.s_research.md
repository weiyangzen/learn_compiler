# Research: sources/llvm-project/lld/test/ELF/i386-reloc8-reloc16-addend.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: # 0x3 + addend(-1) = 0x02 # 0x3 + addend(-2) = 0x0100

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: image base address handling, scripted text address placement, disassembly or raw section inspection.
- Notable sections/directives: `.und`.
- Notable symbols/labels: `und`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386-pc-linux-gnu %s -o %t1.o`; `ld.lld --image-base=0x0 -Ttext=0x0 %t1.o -o %t.out`; `llvm-objdump -s -t %t.out | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-objdump`.

## Dependencies
- requires `x86`
- target triples `i386-pc-linux-gnu`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 4 CHECK-related line(s), and 17 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
