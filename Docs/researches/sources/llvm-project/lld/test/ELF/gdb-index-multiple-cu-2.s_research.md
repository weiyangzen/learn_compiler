# Research: sources/llvm-project/lld/test/ELF/gdb-index-multiple-cu-2.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: %t.o has 2 CUs while %t1 has 1, thus _start in %t1.o should have cuIndex 2. attributes << 24 | cuIndex = 48 << 24 | 2 = 0x30000002

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data, DWARF dump validation.
- Notable sections/directives: `.debug_abbrev`, `.debug_info`.
- Notable symbols/labels: `.Lcu_begin0`, `.Lcu_end0`, `.Lcu_begin1`, `.Lcu_end1`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/gdb-index-multiple-cu-2.s -o %t1.o`; `ld.lld --gdb-index %t.o %t1.o -o %t 2>&1 | count 0`; `llvm-dwarfdump -gdb-index %t | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-dwarfdump`, `count`.
- Expected outcomes include debug index content is validated.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- external/input fixtures `gdb-index-multiple-cu-2.s`
- tools `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, `FileCheck`, `count`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 2 CHECK-related line(s), and 36 total source lines.
- Primary validation tools: `FileCheck`, `llvm-dwarfdump`, `count`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
