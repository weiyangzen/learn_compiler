# Research: sources/llvm-project/lld/test/ELF/gnu-unique.s
## Purpose
This file checks handling of GNU unique symbols in ELF symbol tables and dynamic linking. Source comments emphasize: Check that STB_GNU_UNIQUE is treated as a global and ends up in the dynamic symbol table as STB_GNU_UNIQUE. GNU:        Name: symb

## Important APIs/Data Structures
- Uses `STB_GNU_UNIQUE` binding, dynamic symbol entries, visibility, and relocation references to unique definitions.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, ELF metadata inspection.
- Notable sections/directives: `.text`, `.data`.
- Notable symbols/labels: `_start`, `symb`.
- Relocation or modifier cues: `@gnu_unique_object`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t`; `ld.lld %t -shared -o %tout.so`; `llvm-readobj --dyn-syms %tout.so | FileCheck -check-prefix=GNU %s`; `ld.lld %t -shared -o %tout.so --gnu-unique`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Connects assembler symbol binding, LLD symbol resolution, dynamic symbol export, and readobj symbol-table checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Treating unique symbols as ordinary globals can change interposition and singleton semantics expected by C++ runtimes and dynamic loaders.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 0 CHECK-related line(s), and 39 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
