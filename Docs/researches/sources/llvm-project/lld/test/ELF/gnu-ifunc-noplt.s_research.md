# Research: sources/llvm-project/lld/test/ELF/gnu-ifunc-noplt.s
## Purpose
This file covers GNU indirect function (`STT_GNU_IFUNC`) lowering, resolver relocations, and PLT/GOT behavior. Source comments emphasize: / Test -z ifunc-noplt. / The default -z text is not compatible with -z ifunc-noplt. INCOMPATIBLE: -z text and -z ifunc-noplt may not be used together

## Important APIs/Data Structures
- Key structures are `STT_GNU_IFUNC` symbols, `.plt`/`.iplt`, `.got.plt`, `R_*_IRELATIVE`, `JUMP_SLOT`, `GLOB_DAT`, and dynamic-table size tags.
- Target coverage in this file is x86-64.
- Specific exercised features: SYSV hash table selection, shared object linking, negative diagnostic checking, ELF metadata inspection, disassembly or raw section inspection, GNU ifunc symbol typing.
- Notable sections/directives: `.text`.
- Notable symbols/labels: `foo`, `bar`, `_start`.
- Relocation or modifier cues: `R_X86_64_PLT32`, `R_X86_64_JUMP_SLOT`, `@plt`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-freebsd %S/Inputs/shared2-x86-64.s -o %t1.o`; `ld.lld %t1.o --shared -soname=so -o %t.so`; `llvm-mc -filetype=obj -triple=x86_64-pc-freebsd %s -o %t.o`; `not ld.lld -z ifunc-noplt %t.o -o /dev/null 2>&1| FileCheck --check-prefix=INCOMPATIBLE %s`; `... (4 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`, `expected-failure harness`.
- Expected outcomes include check prefixes: INCOMPATIBLE, DISASM; expected diagnostics are part of the contract; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-freebsd`
- external/input fixtures `shared2-x86-64.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Links symbol type classification to PLT synthesis, dynamic relocation emission, shared-object interaction, and disassembly/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Ifunc handling crosses static and dynamic relocation paths; wrong relocation ordering, preemptibility classification, canonical PLT decisions, or architecture-specific relocation forms can break process startup before user code runs.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 8 RUN line(s), 9 CHECK-related line(s), and 77 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
