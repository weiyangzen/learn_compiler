# Research: sources/llvm-project/lld/test/ELF/i386-tlsdesc-gd.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: GD-REL:      .rel.dyn { GD-REL-NEXT:   0x2258 R_386_TLS_DESC - GD-REL-NEXT:   0x2248 R_386_TLS_DESC a

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.tbss`.
- Notable symbols/labels: `a`, `b`.
- Relocation or modifier cues: `R_386_TLS_DESC`, `R_386_TLS_TPOFF`, `@tlsdesc`, `@tlscall`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386 %s -o %t.o`; `echo '.tbss; .globl c; c: .zero 4' | llvm-mc -filetype=obj -triple=i386 - -o %t1.o`; `ld.lld -shared -soname=t1.so %t1.o -o %t1.so`; `ld.lld -shared -z now %t.o %t1.o -o %t.so`; `... (10 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`.
- Expected outcomes include check prefixes: GD-REL, GD, GD-RELA, NOREL, LE, IE-REL, IE.

## Dependencies
- requires `x86`
- target triples `i386`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 14 RUN line(s), 0 CHECK-related line(s), and 113 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
