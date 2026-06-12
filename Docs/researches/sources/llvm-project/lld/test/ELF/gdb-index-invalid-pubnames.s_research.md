# Research: sources/llvm-project/lld/test/ELF/gdb-index-invalid-pubnames.s
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs.

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is x86-64.
- Specific exercised features: LLD generated .gdb_index data, negative diagnostic checking.
- Notable sections/directives: `.debug_abbrev`, `.debug_info`, `.debug_gnu_pubnames`.
- Notable symbols/labels: `.LCUBegin`, `.LUnitBegin`, `.LUnitEnd`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t`; `ld.lld --gdb-index %t -o /dev/null 2>&1 | FileCheck %s`.
- Validation uses `FileCheck`.
- Expected outcomes include expected diagnostics are part of the contract; debug index content is validated.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `FileCheck`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 2 RUN line(s), 1 CHECK-related line(s), and 26 total source lines.
- Primary validation tools: `FileCheck`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
