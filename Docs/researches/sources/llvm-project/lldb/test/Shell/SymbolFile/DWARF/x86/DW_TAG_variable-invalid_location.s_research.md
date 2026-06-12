# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_TAG_variable-invalid_location.s

## Purpose
This test checks that LLDB reports an invalid DWARF location expression opcode cleanly instead of crashing or silently producing a value.

## Important APIs/Data Structures
The synthetic DWARF defines a `long` variable `var` whose `DW_AT_location` expression begins with invalid opcode `0xff`, followed by otherwise valid constant stack-value bytes.

## Control Flow
`llvm-mc` assembles the object, LLDB runs `target variable var`, and FileCheck expects an unhandled-opcode diagnostic in the value field.

## Dependencies
It depends on x86_64 Linux assembly, LLDB DWARF expression error reporting, and FileCheck.

## Integration Points
The file exercises DWARFExpression parser/evaluator error propagation into variable display.

## Risks
If LLDB continues after the invalid opcode, it may print misleading data. If it treats the error as fatal, it may fail the entire command instead of annotating the variable.

## Test and Build Signals
Success is `(long) var = <unhandled opcode DW_OP_unknown_ff in DWARFExpression>`.
