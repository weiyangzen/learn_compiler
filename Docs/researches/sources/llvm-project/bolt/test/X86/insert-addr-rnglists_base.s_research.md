# Research: sources/llvm-project/bolt/test/X86/insert-addr-rnglists_base.s

## Purpose
Checks that BOLT inserts both `DW_AT_rnglists_base` and `DW_AT_addr_base` while converting low/high PC attributes into ranges.

## Important APIs/Data Structures
The source has a single `main` and DWARF info that initially lacks `DW_AT_addr_base`; the CU uses direct address forms for text coverage.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `.debug_info`, `.debug_abbrev`, `.debug_aranges`, `.debug_line`, `.debug_str`, `.note.GNU-stack`.

## Control Flow
After `--update-debug-sections`, FileCheck expects `DW_AT_ranges [DW_FORM_rnglistx]`, then `DW_AT_rnglists_base`, then `DW_AT_addr_base`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates DWARF abbrev mutation, rnglist-index emission, and addr table creation for inputs missing address-base metadata.

## Risks
Missing base attributes would make indexed ranges or addresses undecodable for consumers.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t1.o`
- `RUN: %clang %cflags -dwarf-5 %t1.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.exe | FileCheck --check-prefix=PRECHECK %s`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `POSTCHECK: DW_AT_ranges [DW_FORM_rnglistx]`
- `POSTCHECK: DW_AT_rnglists_base [DW_FORM_sec_offset]	(0x0000000c)`
- `POSTCHECK-NEXT: DW_AT_addr_base [DW_FORM_sec_offset]	(0x00000008)`

