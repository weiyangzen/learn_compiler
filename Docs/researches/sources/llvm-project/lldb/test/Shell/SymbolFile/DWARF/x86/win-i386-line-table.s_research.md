# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/win-i386-line-table.s

## Purpose
This assembly test verifies LLDB can read a DWARF line table for a 32-bit Windows binary even when the host/debugger address size differs.

## Important APIs/data structures
The file emits an i686 Windows function `_entry`, DWARF compile-unit metadata, and a `.debug_line` table for `win-i386-line-table.c`.

## Control flow
`llvm-mc` assembles a COFF object, `lld-link` creates an executable with DWARF debug info, and LLDB runs `image dump line-table -v win-i386-line-table.c`.

## Dependencies
It requires `lld`, `llvm-mc`, `lld-link`, `%lldb`, `FileCheck`, and i686 Windows GNU target support.

## Integration points
It exercises LLDB line-table parsing for PE/COFF DWARF, 32-bit address handling, and source-line display.

## Risks
Address-size assumptions can corrupt line-table address decoding, especially when parsing 32-bit debug info on a 64-bit host.

## Test/build signals
Expected output identifies the line table for `win-i386-line-table.c` and entries at `0x00401000` and `0x00401001` for line `2:1`.
