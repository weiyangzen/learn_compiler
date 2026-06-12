# Research: sources/llvm-project/bolt/test/X86/dwarf5-multiple-dw-op-addrx-locexpr.s

## Purpose
Covers a `DW_FORM_exprloc` variable location containing multiple `DW_OP_addrx` operations separated by `DW_OP_piece` operators.

## Important APIs/Data Structures
The test defines `_Z4loadv`, `_Z5storeii`, `main`, two static object symbols, and DWARF v5 sections where one variable's location is a composite address expression.

Source-level symbols observed: `_Z4loadv`, `_Z5storeii`, `main`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
Pre-BOLT dumps show addrx indexes 0 and 1 for the composite variable. Post-BOLT checks expect both operands rewritten to new indexes 2 and 3 without disturbing the `DW_OP_piece 0x4` boundaries.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates with BOLT's expression walker, address-table extension, and variable-location preservation for composite objects.

## Risks
A partial rewrite would update only the first address operand, mis-size the expression, or corrupt the composite piece layout.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t1.o`
- `RUN: %clang %cflags -dwarf-5 %t1.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.exe | FileCheck --check-prefix=PRECHECK %s`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck --check-prefix=CHECK %s`

Representative check anchors:
- `PRECHECK: DW_TAG_variable`
- `PRECHECK: DW_AT_name [DW_FORM_strx1]`
- `PRECHECK: DW_AT_type [DW_FORM_ref4]`
- `PRECHECK: DW_AT_decl_file [DW_FORM_data1]`
- `PRECHECK: DW_AT_decl_line [DW_FORM_data1]`
- `PRECHECK: DW_AT_location [DW_FORM_exprloc]  (DW_OP_addrx 0x0, DW_OP_piece 0x4, DW_OP_addrx 0x1, DW_OP_piece 0x4)`
- `CHECK: DW_TAG_variable`
- `CHECK: DW_AT_name [DW_FORM_strx1]`

