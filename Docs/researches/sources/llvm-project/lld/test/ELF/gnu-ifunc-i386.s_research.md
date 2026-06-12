# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-i386.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior.

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is i386.
- Specific exercised features: ELF metadata inspection, disassembly or raw section inspection, GNU ifunc symbol typing.
- Notable sections/directives: `.text`.
- Notable symbols/labels: `bar`, `bar_resolver`, `foo`, `foo_resolver`, `_start`.
- Relocation or modifier cues: `R_386_IRELATIVE`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686-pc-linux %s -o %t.o`; `ld.lld -static %t.o -o %tout`; `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %tout | FileCheck %s --check-prefix=DISASM`; `llvm-readobj -r --symbols --sections %tout | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: DISASM; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 100 CHECK-related line(s), and 154 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
