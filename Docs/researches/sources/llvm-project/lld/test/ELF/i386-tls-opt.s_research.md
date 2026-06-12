# Research: sources/llvm-project/lld/test/ELF/i386-tls-opt.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: NORELOC:      Relocations [ NORELOC-NEXT: ] DISASM:      Disassembly of section .text:

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.tbss`, `.text`.
- Notable symbols/labels: `tls0`, `tls1`, `___tls_get_addr`, `_start`.
- Relocation or modifier cues: `@object`, `@nobits`, `@function`, `@tlsldm`, `@plt`, `@dtpoff`, `@GOT`, `@gotntpoff`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686 %s -o %t.o`; `ld.lld %t.o -o %t1`; `llvm-readobj -r %t1 | FileCheck --check-prefix=NORELOC %s`; `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t1 | FileCheck --check-prefix=DISASM %s`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: NORELOC, DISASM; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 0 CHECK-related line(s), and 78 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
