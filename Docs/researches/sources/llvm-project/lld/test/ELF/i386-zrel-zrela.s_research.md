# Research: sources/llvm-project/lld/test/ELF/i386-zrel-zrela.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: # The i386 psABI uses Elf64_Rela relocation entries. We produce # Elf32_Rel dynamic relocations by default, but can use Elf32_Rela with -z rela. REL:      REL      {{.*}}

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, ELF metadata inspection.
- Notable sections/directives: `.text1`, `.data`.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `R_386_RELATIVE`, `R_386_GLOB_DAT`, `R_386_TLS_TPOFF`, `R_386_32`, `R_386_JUMP_SLOT`, `@PLT`, `@GOT`, `@GOTNTPOFF`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i386 %s -o %t.o`; `ld.lld -shared %t.o -o %t.so --noinhibit-exec`; `llvm-readobj -d -r -x .data -x .got.plt %t.so | FileCheck --check-prefix=REL %s`; `ld.lld -shared -z rel %t.o -o %t1.so`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include check prefixes: REL, RELA.

## Dependencies
- requires `x86`
- target triples `i386`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 0 CHECK-related line(s), and 77 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
