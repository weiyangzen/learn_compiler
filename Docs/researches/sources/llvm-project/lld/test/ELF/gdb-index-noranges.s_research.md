# Research: sources/llvm-project/lld/test/ELF/gdb-index-noranges.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: # Input is reduced from following code and invocation: # clang++ -gsplit-dwarf -c test.ii -o test.s -S # clang version: 6.0.0 (trunk 318293)

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data.
- Notable sections/directives: `.debug_str`, `.debug_abbrev`, `.debug_info`.
- Notable symbols/labels: `.Lskel_string0`, `.Lskel_string1`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o`; `ld.lld --gdb-index %t1.o -o /dev/null`.
- Expected outcomes include debug index content is validated.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- tools `llvm-mc`, `ld.lld`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 2 RUN line(s), 0 CHECK-related line(s), and 49 total source lines.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
