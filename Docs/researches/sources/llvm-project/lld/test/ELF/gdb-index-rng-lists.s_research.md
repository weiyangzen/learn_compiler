# Research: sources/llvm-project/lld/test/ELF/gdb-index-rng-lists.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: FIXME: Remove this once lld correctly returns non-zero on errors like this There's no other behavior to test hidden behind this error - lld only parses the CU for the address ranges, it doesn't need to decode any strings.

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data, negative diagnostic checking, DWARF dump validation.
- Notable sections/directives: `.text`, `.text._Z3zedv`, `.text.main`, `.debug_str_offsets`, `.debug_str`, `.debug_abbrev`, `.debug_info`, `.debug_rnglists`, `.debug_addr`.
- Notable symbols/labels: `.Lfunc_begin0`, `.Lfunc_end0`, `.Lfunc_begin1`, `.Lfunc_end1`, `.Lstr_offsets_base0`, `.Linfo_string0`, `.Lcu_begin0`, `.Ldebug_rnglist_table_start0`, `.Lrnglists_table_base0`, `.Ldebug_ranges0`, `.Ldebug_rnglist_table_end0`, `.Laddr_table_base0`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o`; `ld.lld --gdb-index %t1.o -o %t 2>&1 | FileCheck --check-prefix=LLD %s`; `llvm-dwarfdump -gdb-index %t | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-dwarfdump`.
- Expected outcomes include check prefixes: LLD; expected diagnostics are part of the contract; debug index content is validated.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, `FileCheck`, `count`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 3 RUN line(s), 4 CHECK-related line(s), and 207 total source lines.
- Primary validation tools: `FileCheck`, `llvm-dwarfdump`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
