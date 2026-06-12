# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_OP_piece-struct.s

## Purpose
This test verifies LLDB can assemble a full structure value from multiple `DW_OP_piece` stack-value fragments.

## Important APIs/Data Structures
The DWARF defines `auto_reset` with pointer `ptr` and bool `prev`. The `reset` variable location expression pushes `0xdeadbeefbaadf00d` as the first 8-byte piece and zero as the second 8-byte piece.

## Control Flow
The object is assembled with `llvm-mc`, LLDB prints `target variable reset`, and FileCheck validates both children.

## Dependencies
It depends on x86_64 Linux assembly, DWARF expression evaluation, LLDB aggregate value rendering, and FileCheck.

## Integration Points
The file targets `DW_OP_piece` handling for aggregate variables, stack-value conversion to byte buffers, and child member extraction.

## Risks
Piece ordering, piece size, and target endianness must stay consistent. A regression may print the aggregate but swap or truncate child values.

## Test and Build Signals
Success is `ptr = 0xdeadbeefbaadf00d` and `prev = false` for `reset`.
