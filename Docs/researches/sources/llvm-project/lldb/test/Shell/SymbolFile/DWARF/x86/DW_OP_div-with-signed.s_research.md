# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_OP_div-with-signed.s

## Purpose
This hand-crafted x86 test verifies LLDB evaluates `DW_OP_div` with signed values correctly during expression evaluation.

## Important APIs/Data Structures
The assembly defines `main`, global `g`, DWARF v5-ish string/address metadata, and a variable/expression setup derived from optimized Clang output that produces the desired division operation.

## Control Flow
The test compiles the assembly with Clang for x86_64 Linux, runs LLDB, evaluates `g` with `expression -T -- g`, and checks that the result is `2`.

## Dependencies
It depends on Clang's assembler path, LLDB expression evaluation, DWARF expression opcode support, and FileCheck.

## Integration Points
The file targets DWARFExpression arithmetic semantics, especially signed division behavior inside LLDB's evaluator.

## Risks
The source comments document a previous wrong result of `0`; integer signedness and stack value type width can regress without parser failures.

## Test and Build Signals
Success is `(int) $0 = 2`.
