# Research: sources/llvm-project/lld/test/ELF/i386-tls-ld-preemptable.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: We used to error on R_386_TLS_LDO_32 to preemptable symbols. i is STB_GLOBAL and preemptable.

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, disassembly or raw section inspection.
- Notable sections/directives: `.tbss`.
- Notable symbols/labels: `i`.
- Relocation or modifier cues: `R_386_TLS_LDO_32`, `@TLSLDM`, `@PLT`, `@DTPOFF`, `@nobits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386 %s -o %t.o`; `ld.lld %t.o -shared -o %t.so`; `llvm-objdump -d --no-show-raw-insn %t.so | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-objdump`.

## Dependencies
- requires `x86`
- target triples `i386`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 1 CHECK-related line(s), and 18 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
