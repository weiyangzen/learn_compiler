# Research: sources/llvm-project/bolt/test/X86/dwarf5-types-forward-cross-reference.s

## Purpose
Tests the complementary DWARF v5 type-unit case where CUs refer forward to type units or DIEs emitted later in the debug stream.

## Important APIs/Data Structures
Like the backward variant, it uses COMDAT type units, compile units, type signatures, structure DIEs, variable DIEs, and `DW_FORM_ref_addr` references.

Source-level symbols observed: `main`, `_Z3foov`.

Relevant sections/directives observed: `.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
The BOLT run updates debug sections with threaded CU processing; the postcheck expects valid DWARF v5 type units and variable type references resolving to `Foo`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates with deferred reference resolution in BOLT's DWARF writer and type-unit remapping.

## Risks
Forward references are sensitive to allocation order; a regression can encode old offsets before the final destination DIE offsets are known.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: %clang %cflags -gdwarf-5 %t.o -o %t.exe`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `POSTCHECK: Type Unit`
- `POSTCHECK-SAME: version = 0x0005`
- `POSTCHECK: Type Unit`
- `POSTCHECK-SAME: version = 0x0005`
- `POSTCHECK: Type Unit`
- `POSTCHECK-SAME: version = 0x0005`
- `POSTCHECK: Type Unit`
- `POSTCHECK-SAME: version = 0x0005`

