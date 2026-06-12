# Research: sources/llvm-project/bolt/test/X86/high_pc_udata.s

## Purpose
Checks conversion of a DWARF `DW_AT_high_pc` encoded as `DW_FORM_udata` into ranges while preserving following attributes.

## Important APIs/Data Structures
The file hand-edits DWARF v4-style debug info so CU `DW_AT_high_pc` is a one-byte UDATA value followed by `DW_AT_name`; `main` is the only function.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
Post-BOLT dwarfdump must show `DW_AT_ranges [DW_FORM_sec_offset]` and then the `DW_AT_name` for `main.cpp`, proving the variable-length high_pc field was consumed correctly.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT's DWARF high_pc form parser, abbrev rewriting, and section-offset range emission.

## Risks
A wrong byte length for `DW_FORM_udata` would shift the parse stream and corrupt all attributes after high_pc.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux %s -o %t1.o`
- `RUN: %clang %cflags %t1.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --update-debug-sections`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.exe | FileCheck --check-prefix=PRECHECK %s`
- `RUN: llvm-dwarfdump --show-form --verbose --debug-info %t.bolt | FileCheck --check-prefix=POSTCHECK %s`

Representative check anchors:
- `PRECHECK: DW_AT_high_pc [DW_FORM_udata]	(15)`
- `PRECHECK-NEXT: DW_AT_name [DW_FORM_strp]`
- `PRECHECK-SAME: "main.cpp"`
- `POSTCHECK: DW_AT_ranges [DW_FORM_sec_offset]`
- `POSTCHECK-NEXT: [`
- `POSTCHECK-NEXT: DW_AT_name [DW_FORM_strp]`
- `POSTCHECK-SAME: "main.cpp"`

