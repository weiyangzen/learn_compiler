# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/DW_OP_piece-O3.c

## Purpose
This C test checks that LLDB can read an optimized variable whose DWARF location uses `DW_OP_piece` and includes a piece with a file address.

## Important APIs/Data Structures
The relevant data is the static array `array[5] = {0, 1, 2, 3, 4}`. Function `func` is marked `noinline` and increments `array[2]`.

## Control Flow
`main` calls `func`, which increments `array[2]` from `2` to `3`, then returns. LLDB breaks after the call and evaluates `array[2]`.

## Dependencies
It is unsupported on Windows. The test uses `%clang_host -O3 -gdwarf`, LLDB, and FileCheck. It depends on the compiler producing the intended split DWARF location for `array`.

## Integration Points
It integrates with LLDB's expression evaluator and DWARF location evaluator for optimized variables and piecewise locations.

## Risks
Compiler output at `-O3` may change the exact location expression across compiler versions. The source line used for the breakpoint must remain stable.

## Test and Build Signals
The checked signal is `p/x array[2]` producing `(char) 0x03`, confirming LLDB read the updated byte through the piecewise location.
