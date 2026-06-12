# Research: sources/llvm-project/lld/test/ELF/i386-linkonce.s
## Purpose
This file exercises 32-bit x86 ELF relocation, PLT/GOT, TLS, CET, merge, linkonce, and retpoline behavior. Source comments emphasize: # crti.o in i386 glibc<2.32 has .gnu.linkonce.t.__x86.get_pc_thunk.bx that is # not fully supported. Test that we don't report # "relocation refers to a symbol in a discarded section: __x86.get_pc_thunk.bx".

## Important APIs/Data Structures
- Key structures are i386 relocation records (`R_386_*`), `.rel.*` sections, `.plt`, `.got`, TLS model relocations, feature notes, and disassembled instruction sequences.
- Target coverage in this file is i386.
- Specific exercised features: shared object linking, multi-input lit fixture generation.
- Notable sections/directives: `.gnu.linkonce.t.__x86.get_pc_thunk.bx`, `.text.__x86.get_pc_thunk.bx`.
- Notable symbols/labels: `_start`, `__x86.get_pc_thunk.bx`, `__libc_csu_init`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t`; `llvm-mc -filetype=obj -triple=i386 %t/a.s -o %t/a.o`; `llvm-mc -filetype=obj -triple=i386 %t/crti.s -o %t/crti.o`; `llvm-mc -filetype=obj -triple=i386 %t/elf-init.s -o %t/elf-init.o`; `... (2 more RUN lines)`.

## Dependencies
- requires `x86`
- target triples `i386`
- tools `llvm-mc`, `ld.lld`, `split-file`

## Integration Points
- Integrates i386 assembler relocations with LLD target relocation evaluation, relaxation, dynamic relocation generation, and FileCheck assertions over readobj/objdump output.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- i386 uses REL relocations and compact instruction encodings; addend recovery, range checking, TLS relaxation, and PLT hardening can regress with small layout changes.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 6 RUN line(s), 0 CHECK-related line(s), and 35 total source lines.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
