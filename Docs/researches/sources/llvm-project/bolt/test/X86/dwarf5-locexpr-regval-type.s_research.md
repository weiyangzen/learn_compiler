# Research: sources/llvm-project/bolt/test/X86/dwarf5-locexpr-regval-type.s

## Purpose
Checks BOLT handling of `DW_OP_regval_type` inside `DW_FORM_exprloc`, especially the DIE-reference operand that must be adjusted when debug info is rewritten.

## Important APIs/Data Structures
The source defines a minimal `main`, a CU DIE, a subprogram DIE, a variable DIE with an exprloc, and a `DW_TAG_base_type` named `int`. The location expression uses opcode `0xa5`, register number 200, and a ULEB128 type DIE offset.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_line`.

## Control Flow
BOLT updates debug sections and the test dumps `.debug_info`; FileCheck verifies the variable location still decodes as `DW_OP_regval_type 0xc8` and that the rewritten type reference resolves to a `DW_TAG_base_type`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This exercises BOLT's DWARF expression parser, ULEB128 byte copying, and DIE-offset remapping.

## Risks
The main risk is treating both operands as relocatable DIE references or copying neither correctly; multi-byte register ULEB128 encoding makes operand-boundary mistakes visible.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: %clang %cflags -dwarf-5 %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections 2>&1 | \`
- `RUN:   FileCheck %s --check-prefix CHECK-BOLT`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck %s`

Representative check anchors:
- `CHECK: DW_TAG_variable`
- `CHECK: DW_AT_location [DW_FORM_exprloc]`
- `CHECK-SAME: DW_OP_regval_type 0xc8 (0x[[#%.8x,TYPE:]] ->`
- `CHECK: 0x[[#TYPE]]: DW_TAG_base_type`
- `CHECK-BOLT-NOT: BOLT-WARNING`

