# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-nosym.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior. Source comments emphasize: Check that no __rela_iplt_end/__rela_iplt_start appear in symtab if there is no references to them.

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is x86-64.
- Specific exercised features: ELF metadata inspection, GNU ifunc symbol typing.
- Notable sections/directives: `.text`.
- Notable symbols/labels: `foo`, `bar`, `_start`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; `ld.lld -static %t.o -o %tout`; `llvm-readobj --symbols %tout | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include absence checks guard against unwanted output.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 4 CHECK-related line(s), and 27 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
