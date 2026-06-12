# Research: sources/llvm-project/bolt/test/X86/dwarf5-locexpr-addrx.s

## Purpose
Validates BOLT DWARF v5 debug-section rewriting for `DW_AT_location` encoded as `DW_FORM_exprloc` containing `DW_OP_addrx` operands.

## Important APIs/Data Structures
The fixture builds globals `x` and `y`, functions `_Z3usePiS_` and `main`, and hand-written `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_addr`, and `.debug_line` sections. The important data structure is the address table indexed by `DW_OP_addrx` from variable location expressions.

Source-level symbols observed: `_Z3usePiS_`, `main`, `x`, `y`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
The executable code mutates globals and returns a sum, but the test control flow is driven by assembling, linking, running `llvm-bolt --update-debug-sections`, then comparing pre- and post-BOLT `llvm-dwarfdump` output. The expected transformation changes variable location addrx indexes from 0/1 to 2/3 after BOLT emits new address table entries.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates with BOLT's DWARF expression rewriter, address table rebuilding, and `llvm-dwarfdump` form display.

## Risks
A regression would leave stale `DW_OP_addrx` indexes, point variable locations at the wrong global addresses, or corrupt adjacent exprloc bytes while resizing/re-emitting debug info.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %tmain.o`
- `RUN: %clang %cflags -dwarf-5 %tmain.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.exe | FileCheck --check-prefix=PRECHECK %s`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `PRECHECK: version = 0x0005`
- `PRECHECK: DW_TAG_variable`
- `PRECHECK: DW_AT_location [DW_FORM_exprloc]  (DW_OP_addrx 0x0)`
- `PRECHECK: DW_TAG_variable`
- `PRECHECK: DW_AT_location [DW_FORM_exprloc]  (DW_OP_addrx 0x1)`
- `PRECHECK-EMPTY: `
- `POSTCHECK: version = 0x0005`
- `POSTCHECK: DW_TAG_variable`

