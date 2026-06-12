# Research: sources/llvm-project/bolt/test/X86/exceptions-compact.s

## Purpose
Verifies BOLT can rewrite compact LSDA call-site data in `.gcc_except_table` in place for no-PIE, PIE, and shared binaries.

## Important APIs/Data Structures
The source defines `foo`, `_start`, landing pads, CFI LSDA directives, and an exception table using ULEB128 call-site fields.

Source-level symbols observed: `foo`, `_start`.

Relevant sections/directives observed: `.gcc_except_table`.

## Control Flow
Each binary shape is passed through `llvm-bolt --strict`; the checks require the message `rewriting .gcc_except_table in-place` and no `.bolt.org.gcc_except_table` section in section headers.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates exception metadata rewriting, CFI LSDA references, and ELF output-section decisions across relocation models.

## Risks
If BOLT cannot compactly overwrite ULEB128 LSDA fields, it may create extra sections or leave exception landing-pad metadata inconsistent.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: ld.lld --no-pie %t.o -o %t.exe -q`
- `RUN: ld.lld --pie %t.o -o %t.pie -q`
- `RUN: ld.lld --shared %t.o -o %t.so -q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --strict \`
- `RUN:   | FileCheck --check-prefix=CHECK-BOLT %s`
- `RUN: llvm-bolt %t.pie -o %t.pie.bolt --strict \`
- `RUN:   | FileCheck --check-prefix=CHECK-BOLT %s`

Representative check anchors:
- `CHECK-BOLT: rewriting .gcc_except_table in-place`
- `CHECK-ELF-NOT: .bolt.org.gcc_except_table`

