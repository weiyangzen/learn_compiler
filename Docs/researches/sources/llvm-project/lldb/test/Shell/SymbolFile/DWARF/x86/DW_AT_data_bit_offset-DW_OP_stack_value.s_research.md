# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_data_bit_offset-DW_OP_stack_value.s

## Purpose
This test verifies LLDB can evaluate a stack-value DWARF expression and render bitfields described with `DW_AT_data_bit_offset`.

## Important APIs/Data Structures
The assembly builds a DWARF type layout with bitfield members using `DW_AT_bit_size` and `DW_AT_data_bit_offset`, plus a variable location expression that produces a value via `DW_OP_stack_value`.

## Control Flow
The object is assembled, LLDB prints the target variable, and FileCheck validates that the aggregate and its bitfield values are decoded correctly.

## Dependencies
It depends on `llvm-mc`, x86_64 object support, LLDB DWARF expression evaluation, and FileCheck.

## Integration Points
The file exercises SymbolFileDWARF's bitfield layout importer and LLDB's ability to treat expression results as object bytes for child extraction.

## Risks
Bit numbering conventions differ across producers and ABIs. A regression may appear as subtly wrong child values rather than a complete evaluation failure.

## Test and Build Signals
The pass signal is the expected LLDB variable rendering of the stack-produced aggregate with correct data-bit-offset bitfield children.
