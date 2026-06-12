# Research: sources/llvm-project/lld/test/ELF/i386-tls-ie-shared.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: GOTRELSHARED:     Section { GOTRELSHARED:      Name: .got GOTRELSHARED-NEXT:   Type: SHT_PROGBITS

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.tbss`, `.text`, `test`.
- Notable symbols/labels: `tlslocal0`, `tlslocal1`, `___tls_get_addr`, `_start`.
- Relocation or modifier cues: `R_386_RELATIVE`, `R_386_TLS_TPOFF`, `@object`, `@nobits`, `@function`, `@indntpoff`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686-pc-linux %s -o %t.o`; `llvm-mc -filetype=obj -triple=i686-pc-linux %p/Inputs/tls-opt-iele-i686-nopic.s -o %tso.o`; `ld.lld -shared -soname=t.so %tso.o -o %tso`; `ld.lld -shared %t.o %tso -o %t1`; `... (2 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: GOTRELSHARED, DISASMSHARED; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686-pc-linux`
- external/input fixtures `tls-opt-iele-i686-nopic.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 6 RUN line(s), 0 CHECK-related line(s), and 112 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
