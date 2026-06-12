# Research: sources/llvm-project/bolt/test/X86/dwarf5-rangeoffset-to-rangeindex.s

## Purpose
Validates conversion of DWARF v5 `DW_AT_ranges [DW_FORM_sec_offset]` into indexed `DW_FORM_rnglistx` form.

## Important APIs/Data Structures
The source provides split text sections for `_Z3foov` and `main`, a `.debug_rnglists` contribution with an offset-based range list, and compile-unit attributes that reference it.

Source-level symbols observed: `_Z3foov`, `main`.

Relevant sections/directives observed: `.text._Z3foov`, `.text.main`, `.debug_info`, `.debug_abbrev`, `.debug_aranges`, `.debug_rnglists`, `.debug_line`, `.debug_str`, `.debug_line_str`, `.note.GNU-stack`.

## Control Flow
With `--always-convert-to-ranges`, BOLT rewrites the CU range attribute to rnglistx, emits addr entries for both functions, and inserts `DW_AT_rnglists_base` plus `DW_AT_addr_base` in the expected order.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
The integration point is BOLT's DWARF v5 rnglist-table rewriting for binaries whose input uses section offsets instead of indexed forms.

## Risks
Wrong base computation or index conversion would make the CU cover the wrong functions or produce `llvm-dwarfdump` output that cannot resolve the indexed range list.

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
- `PRECHECK: DW_AT_ranges [DW_FORM_sec_offset]`
- `POSTCHECK: Addrs: [`
- `POSTCHECK-NEXT: 0x[[#%.16x,ADDR:]]`
- `POSTCHECK-NEXT: 0x[[#%.16x,ADDR1:]]`
- `POSTCHECK: version = 0x0005`
- `POSTCHECK: DW_AT_ranges [DW_FORM_rnglistx]`
- `POSTCHECK-SAME: (indexed (0x0) rangelist = 0x00000018`

