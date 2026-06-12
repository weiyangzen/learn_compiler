# Research: sources/llvm-project/lld/test/ELF/gdb-index.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: # Drop .debug_gnu_pubnames and .debug_gnu_pubtypes. # Also drop their relocation sections if --emit-relocs is specified. SECTION-NOT: .debug_gnu_pubnames

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data, relocation preservation, DWARF dump validation, ELF metadata inspection, disassembly or raw section inspection.
- Notable sections/directives: `.text`, `.debug_info`, `.debug_abbrev`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`.
- Notable symbols/labels: `.Ltext0`, `entrypoint`, `.Letext0`.
- Relocation or modifier cues: `@function`, `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/gdb-index.s -o %t2.o`; `ld.lld --gdb-index %t1.o %t2.o -o %t`; `llvm-objdump -d %t | FileCheck %s --check-prefix=DISASM`; `... (16 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `llvm-dwarfdump`.
- Expected outcomes include check prefixes: DISASM, DWARF, SECTION; instruction encoding/layout is verified by disassembly; debug index content is validated.

## Dependencies
- requires `x86, zlib`
- target triples `x86_64-pc-linux`, `x86_64`
- external/input fixtures `gdb-index.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `llvm-dwarfdump`, `FileCheck`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 20 RUN line(s), 6 CHECK-related line(s), and 140 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `llvm-dwarfdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86, zlib`.
