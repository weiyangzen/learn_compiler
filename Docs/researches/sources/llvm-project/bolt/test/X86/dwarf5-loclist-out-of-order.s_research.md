# Research: sources/llvm-project/bolt/test/X86/dwarf5-loclist-out-of-order.s

## Purpose
Verifies BOLT can preserve and rewrite out-of-order DWARF v5 location list entries when the owning function is skipped.

## Important APIs/Data Structures
The fixture has `_Z3usePi`, `main`, a manually reordered `.debug_loclists` contribution, `.debug_addr`, `.debug_info`, and formal-parameter location attributes using loclist indexes.

Source-level symbols observed: `_Z3usePi`, `main`.

Relevant sections/directives observed: `.debug_loclists`, `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
The lit flow skips `main` during BOLT processing, dumps `.debug-loclists`, `.debug_addr`, and `.debug_info`, and checks that base-address entries, offset pairs, startx_length entries, and decoded ranges remain coherent despite nonmonotonic source ordering.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates with BOLT's skipped-function debug preservation path, loclist normalization, and address-index emission.

## Risks
If BOLT assumes sorted ranges, it can reorder semantic locations incorrectly, lose entry-value expressions, or associate loclist entries with the wrong base address.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t1.o`
- `RUN: %clang %cflags -dwarf-5 %t1.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections --skip-funcs=main`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-loclists --debug-addr %t.bolt > %t.txt`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt >> %t.txt`
- `RUN: cat %t.txt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `POSTCHECK: DW_LLE_base_addressx`
- `POSTCHECK-NEXT: DW_LLE_offset_pair`
- `POSTCHECK-NEXT: DW_LLE_offset_pair`
- `POSTCHECK-NEXT: DW_LLE_startx_length`
- `POSTCHECK-NEXT: DW_LLE_end_of_list`
- `POSTCHECK: DW_LLE_base_addressx`
- `POSTCHECK-NEXT: DW_LLE_offset_pair`
- `POSTCHECK-NEXT: DW_LLE_offset_pair`

