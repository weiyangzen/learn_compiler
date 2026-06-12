# Research: sources/llvm-project/lld/test/ELF/gdb-index-invalid-ranges.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: ARCHIVE: ld.lld: warning: {{.*}}gdb-index-invalid-ranges.s.tmp.a(gdb-index-invalid-ranges.s.tmp.o):{{(\(\.debug_info\):)?}} decoding address ranges: invalid range list entry at offset 0x10

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data, negative diagnostic checking, archive extraction behavior.
- Notable sections/directives: `.text.foo1`, `.debug_abbrev`, `.debug_info`, `.debug_ranges`.
- Notable symbols/labels: `f1`, `.Lfunc_begin0`, `.Lfunc_end0`, `.Lcu_begin0`, `.Lunit_begin0`, `.Lunit_end0`, `.Ldebug_ranges0`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `ld.lld --gdb-index -e main %t.o -o /dev/null 2>&1 | FileCheck %s`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/gdb-index-invalid-ranges.obj.s -o %t2.o`; `llvm-ar rc %t.a %t.o`; `... (1 more RUN lines)`.
- Validation uses `FileCheck`.
- Expected outcomes include check prefixes: ARCHIVE; expected diagnostics are part of the contract; debug index content is validated.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`, `x86_64-pc-linux`
- external/input fixtures `gdb-index-invalid-ranges.obj.s`
- tools `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 5 RUN line(s), 1 CHECK-related line(s), and 42 total source lines.
- Primary validation tools: `FileCheck`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
