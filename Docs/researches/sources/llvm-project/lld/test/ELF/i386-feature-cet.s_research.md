# Research: sources/llvm-project/lld/test/ELF/i386-feature-cet.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: CET: Properties: x86 feature: IBT, SHSTK NOCET:     Section Headers NOCET-NOT: .note.gnu.property

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, negative diagnostic checking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `".note.gnu.property"`, `.text`.
- Notable symbols/labels: `func1`, `ifunc`.
- Relocation or modifier cues: `@function`, `@gnu_indirect_function`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386 %s -o %t.o`; `llvm-mc -filetype=obj -triple=i386 %p/Inputs/i386-cet1.s -o %t1.o`; `llvm-mc -filetype=obj -triple=i386 %p/Inputs/i386-cet2.s -o %t2.o`; `llvm-mc -filetype=obj -triple=i386 %p/Inputs/i386-cet3.s -o %t3.o`; `... (22 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`, `llvm-objdump`, `expected-failure harness`.
- Expected outcomes include check prefixes: CET, NOCET, WARN, REPORT_INVALID, CET_REPORT_WARN, CET_REPORT_ERROR, NOSHSTK, GOTPLT, DISASM; expected diagnostics are part of the contract; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i386`
- external/input fixtures `i386-cet1.s`, `i386-cet2.s`, `i386-cet3.s`, `i386-cet4.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 26 RUN line(s), 0 CHECK-related line(s), and 110 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`, `llvm-objdump`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
