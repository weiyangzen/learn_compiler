# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-nonpreemptible.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior. Source comments emphasize: PIC:      {{0*}}[[#%x,O:]] [[#%x,]] R_X86_64_RELATIVE PIC-NEXT:                           R_X86_64_GLOB_DAT      0000000000000000 ext + 0 PIC-NEXT: {{0*}}[[#O-16]]  [[#%x,]] R_X86_64_64            0000000000000000 __rela_iplt_start + 0

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, PIE linking, ELF metadata inspection, disassembly or raw section inspection, multi-input lit fixture generation, GNU ifunc symbol typing.
- Notable sections/directives: `.data`.
- Notable symbols/labels: `qux`, `foo`, `bar`, `unused`, `ext`, `__rela_iplt_start`, `__rela_iplt_end`, `_start`.
- Relocation or modifier cues: `R_X86_64_IRELATIVE`, `R_X86_64_RELATIVE`, `R_X86_64_GLOB_DAT`, `R_X86_64_64`, `@gnu_indirect_function`, `@gotpcrel`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o`; `llvm-mc -filetype=obj -triple=x86_64 b.s -o b.o`; `ld.lld -shared -soname=b.so b.o -o b.so`; `... (7 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- Expected outcomes include check prefixes: DISASM, PIC, PIE; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `split-file`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 11 RUN line(s), 8 CHECK-related line(s), and 92 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
