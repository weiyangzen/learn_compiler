# Research: sources/llvm-project/lld/test/ELF/i386-got-and-copy.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: If there are two relocations such that the first one requires dynamic COPY relocation, the second one requires GOT entry creation, linker should create both - dynamic relocation

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: SYSV hash table selection, shared object linking, ELF metadata inspection.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `R_386_GLOB_DAT`, `R_386_COPY`, `R_386_32`, `@GOT`, `R_386_GOT32`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386-pc-linux \`; `%S/Inputs/copy-in-shared.s -o %t.so.o`; `llvm-mc -filetype=obj -triple=i386-pc-linux %s -o %t.o`; `ld.lld %t.so.o -shared -o %t.so`; `... (2 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include relocation table shape is verified.

## Dependencies
- requires `x86`
- target triples `i386-pc-linux`
- external/input fixtures `copy-in-shared.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 6 RUN line(s), 6 CHECK-related line(s), and 26 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
