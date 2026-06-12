# Research: sources/llvm-project/lld/test/ELF/got32-i386-pie-rw.s
## Purpose
This file tests GOT entry creation, relocation relaxation, and architecture-specific GOT access sequences. Source comments emphasize: Unlike bfd and gold we accept this. OBJ:      Relocations [ OBJ-NEXT:   Section (4) .rel.foobar {

## Important APIs/Data Structures
- The primary data structures are `.got`, `.got.plt`, dynamic/static relocation records, GOT-generating relocation types, and symbols resolved through GOT indirections.
- Target coverage in this file is i386.
- Specific exercised features: PIE linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.foobar`.
- Notable symbols/labels: `foo`, `_start`.
- Relocation or modifier cues: `R_386_GOT32`, `R_386_RELATIVE`, `@GOT`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=i686-pc-linux %s -o %t.o`; `llvm-readobj -r %t.o | FileCheck %s --check-prefix=OBJ`; `ld.lld %t.o -o %t -pie`; `llvm-objdump --no-print-imm-hex -s --section=.foobar --section=.got -r -d -t \`; `... (4 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: OBJ, CHECK, REL, RELA; relocation table shape is verified; instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `x86`
- target triples `i686-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Connects assembler relocation syntax, target relocation relaxation, synthetic GOT layout, dynamic relocations, and objdump/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- GOT optimizations are tightly coupled to relocation semantics; an incorrect entry, addend, or relaxation can produce valid-looking binaries with wrong runtime addresses.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 8 RUN line(s), 9 CHECK-related line(s), and 54 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
