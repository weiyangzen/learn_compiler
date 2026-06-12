# Research: sources/llvm-project/lld/test/ELF/global-offset-table-position-mips.s
## Purpose
This file checks how LLD defines and places `_GLOBAL_OFFSET_TABLE_` and related GOT contents for ELF links. Source comments emphasize: The Mips _GLOBAL_OFFSET_TABLE_ should be defined at the start of the .got

## Important APIs/Data Structures
- The important structures are `.got`, `.got.plt`, dynamic relocations, `_GLOBAL_OFFSET_TABLE_`, target GOT base conventions, and linker-script or synthetic-section address assignment.
- Target coverage in this file is MIPS.
- Specific exercised features: shared object linking, ELF metadata inspection.
- Notable symbols/labels: `a`, `f`, `_start`.
- Relocation or modifier cues: `@object`, `@function`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=mips64-unknown-linux %s -o %t`; `ld.lld -shared %t -o %t2`; `llvm-readelf --sections --symbols %t2 | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readelf`.

## Dependencies
- requires `mips`
- target triples `mips64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`

## Integration Points
- Connects target-specific GOT synthetic sections with linker-script expression handling, relocation relaxation, dynamic section generation, and objdump/readobj checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- GOT base semantics differ by architecture; regressions can break PIC code generation, linker-script symbol definitions, or dynamic loader expectations even when normal symbol resolution succeeds.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 2 CHECK-related line(s), and 26 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readelf`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `mips`.
