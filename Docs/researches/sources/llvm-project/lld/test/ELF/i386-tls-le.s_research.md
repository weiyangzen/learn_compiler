# Research: sources/llvm-project/lld/test/ELF/i386-tls-le.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: # Reject local-exec TLS relocations for -shared. ERR: error: relocation R_386_TLS_LE_32 against var cannot be used with -shared ERR: error: relocation R_386_TLS_LE_32 against var1 cannot be used with -shared

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, PIE linking, negative diagnostic checking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `".tdata"`, `test`.
- Notable symbols/labels: `var`, `var1`, `_start`.
- Relocation or modifier cues: `R_386_TLS_LE_32`, `R_386_TLS_LE`, `@progbits`, `@tpoff`, `@ntpoff`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686 %s -o %t.o`; `ld.lld %t.o -o %t`; `ld.lld %t.o -pie -o %t.pie`; `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t | FileCheck %s --check-prefix=DIS`; `... (4 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`, `expected-failure harness`.
- Expected outcomes include check prefixes: DIS, RELOC, ERR; expected diagnostics are part of the contract; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 8 RUN line(s), 0 CHECK-related line(s), and 56 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
