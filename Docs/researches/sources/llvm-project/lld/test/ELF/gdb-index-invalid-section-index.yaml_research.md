# Research: sources/llvm-project/lld/test/ELF/gdb-index-invalid-section-index.yaml
## Purpose
This file exercises LLD ELF creation or validation of the `.gdb_index` accelerator table from DWARF inputs. Source comments emphasize: # We used to crash if a DWARFAddressRange has invalid SectionIndex (-1). # Such DWARFAddressRange can be produced by clang -c -gdwarf-5 -gmlt before r360678.

## Important APIs/Data Structures
- DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_pubnames`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, and the output `.gdb_index` section are the primary data structures.
- Target coverage in this file is YAML-defined ELF machine metadata.
- Specific exercised features: LLD generated .gdb_index data, YAML-authored ELF object construction.
- Notable symbols/labels: `FileHeader`, `Sections`, `Symbols`.
- Relocation or modifier cues: `R_X86_64_32`, `R_X86_64_64`.

## Control Flow
- The lit flow builds YAML ELF objects with `yaml2obj`, then links them with `ld.lld` under the tested options.
- Representative commands: `yaml2obj %s -o %t.o`; `ld.lld --gdb-index %t.o -o /dev/null`.
- Expected outcomes include debug index content is validated.

## Dependencies
- tools `yaml2obj`, `ld.lld`

## Integration Points
- Integrates LLD debug input parsing with output section construction, symbol table resolution, GC/ICF decisions, and `llvm-dwarfdump` or `llvm-readelf` validation of the produced debug index.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- DWARF parsing is offset-heavy; malformed lengths, missing range lists, discarded sections, TLS symbols, ICF folding, or garbage collection can make CU address tables and name indexes stale if section liveness and relocation adjustment are not synchronized.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 2 RUN line(s), 0 CHECK-related line(s), and 140 total source lines.
- A successful link plus matching inspection output is the main build signal.
