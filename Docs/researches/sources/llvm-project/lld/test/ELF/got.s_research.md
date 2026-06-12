# Research: sources/llvm-project/lld/test/ELF/got.s
## Purpose
This file tests GOT entry creation, relocation relaxation, and architecture-specific GOT access sequences. Source comments emphasize: Unfortunately FileCheck can't do math, so we have to check for explicit 0x202338 - (0x201270 + 2) - 4 = 4290 0x202338 - (0x201276 + 2) - 4 = 4284

## Important APIs/Data Structures
- The primary data structures are `.got`, `.got.plt`, dynamic/static relocation records, GOT-generating relocation types, and symbols resolved through GOT indirections.
- Target coverage in this file is x86-64.
- Specific exercised features: SYSV hash table selection, shared object linking, ELF metadata inspection, disassembly or raw section inspection.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `R_X86_64_GLOB_DAT`, `@GOTPCREL`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t2.o`; `ld.lld -shared %t2.o -soname=t2.so -o %t2.so`; `ld.lld --hash-style=sysv %t.o %t2.so -o %t`; `... (2 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- Expected outcomes include check prefixes: DISASM; relocation table shape is verified.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- external/input fixtures `shared.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`

## Integration Points
- Connects assembler relocation syntax, target relocation relaxation, synthetic GOT layout, dynamic relocations, and objdump/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- GOT optimizations are tightly coupled to relocation semantics; an incorrect entry, addend, or relaxation can produce valid-looking binaries with wrong runtime addresses.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 6 RUN line(s), 18 CHECK-related line(s), and 45 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
