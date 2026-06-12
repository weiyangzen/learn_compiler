# Research: sources/llvm-project/bolt/test/X86/dwarf5-lowpc-highpc-convert.s

## Purpose
Tests conversion of DWARF v5 `DW_AT_low_pc`/`DW_AT_high_pc` ranges into `DW_AT_low_pc` plus indexed `DW_AT_ranges` when `--always-convert-to-ranges` is enabled.

## Important APIs/Data Structures
The file contains a simple `main`, DWARF v5 CU/subprogram abbreviations, an addr table, string offsets, and no initial rnglists base attribute.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
After BOLT, the CU keeps a zero-valued low_pc addrx placeholder, gains `DW_AT_ranges [DW_FORM_rnglistx]`, and receives `DW_AT_rnglists_base` while preserving `DW_AT_addr_base`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This touches BOLT's range-list creation, abbrev mutation, address-table management, and DWARF v5 base-attribute insertion.

## Risks
Risks include off-by-one address indexes, missing base attributes, or producing ranges whose start/end do not match the relocated function extent.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t1.o`
- `RUN: %clang %cflags -dwarf-5 %t1.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections --always-convert-to-ranges`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.exe | FileCheck --check-prefix=PRECHECK %s`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-addr %t.bolt > %t.txt`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt >> %t.txt`
- `RUN: cat %t.txt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `PRECHECK: version = 0x0005`
- `PRECHECK: DW_AT_low_pc`
- `PRECHECK-SAME: DW_FORM_addrx`
- `PRECHECK-SAME: (00000000)`
- `PRECHECK-NEXT: DW_AT_high_pc [DW_FORM_data4]	(0x0000000f)`
- `PRECHECK-NEXT: DW_AT_addr_base [DW_FORM_sec_offset]	(0x00000008)`
- `POSTCHECK: Addrs: [`
- `POSTCHECK-NEXT: 0x[[#%.16x,ADDR:]]`

