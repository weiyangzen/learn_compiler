# Research: sources/llvm-project/bolt/test/X86/dwarf5-types-backward-cross-reference.s

## Purpose
Tests DWARF v5 type-unit rewriting when compile units contain backward cross-CU references to type information.

## Important APIs/Data Structures
The source has multiple COMDAT type units with type signatures, two compile units, `DW_TAG_structure_type` and `DW_TAG_variable` DIEs, and explicit `DW_FORM_ref_addr` references.

Source-level symbols observed: `main`, `_Z3foov`.

Relevant sections/directives observed: `.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
After BOLT updates debug sections in parallel batches, dwarfdump must show all type units as version 5 and resolve variables' ref_addr type references back to `Foo`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT's type-unit cloning, signature preservation, reference-address fixups, and multi-CU scheduling.

## Risks
A backward reference can be unresolved during one-pass rewriting; failures would leave dangling `DW_FORM_ref_addr` values or mix up type signatures.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: %clang %cflags -gdwarf-5 %t.o -o %t.exe`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections --debug-thread-count=4 --cu-processing-batch-size=4`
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

