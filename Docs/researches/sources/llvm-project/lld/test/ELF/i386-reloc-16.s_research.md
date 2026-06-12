# Research: sources/llvm-project/lld/test/ELF/i386-reloc-16.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: OVERFLOW1: relocation R_386_16 out of range: -32769 is not in [-32768, 65535]; references 'a' OVERFLOW2: relocation R_386_16 out of range: 65536 is not in [-32768, 65535]; references 'b'

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: negative diagnostic checking, ELF metadata inspection.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `R_386_16`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386 %s -o %t.o`; `ld.lld %t.o --defsym=a=0 --defsym=b=32768 -o %t`; `llvm-readelf -x .text %t | FileCheck %s`; `not ld.lld %t.o --defsym=a=-1 --defsym=b=0 -o /dev/null 2>&1 | \`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`, `expected-failure harness`.
- Expected outcomes include check prefixes: OVERFLOW1, OVERFLOW2; expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `i386`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 7 RUN line(s), 1 CHECK-related line(s), and 20 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
