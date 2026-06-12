# Research: sources/llvm-project/lldb/include/lldb/Expression/DWARFExpressionList.h

## Purpose
Maps file-address ranges to DWARF location expressions, representing either a single always-valid expression or a location list.

## Important APIs/Data Structures
`DWARFExpressionList` stores a `RangeDataVector` of `DWARFExpression` entries, module weak pointer, DWARF delegate pointer, and function file address. `DWARFExpressionEntry` pairs an optional `AddressRange` with an expression pointer. APIs add/sort/clear expressions, query expression data or entries by address, evaluate the active expression, dump locations, match operands, and link TLS.

## Control Flow
Debug-info readers add expressions with base/end ranges and sort. Runtime lookup converts function load address plus PC into the corresponding file-range entry, then evaluates or dumps that expression.

## Dependencies
Uses `AddressRange`, `Value`, `DWARFExpression`, `RangeMap`, `Module`, `ExecutionContext`, `RegisterContext`, `ABI`, and instruction operand types.

## Integration Points
Used by variables and symbols whose location changes across instruction ranges in a function.

## Risks
Function load/file address translation must be exact. Always-valid single expressions and ranged location lists have different edge semantics.

## Test/Build Signals
Tests should cover range lookup, gaps, boundary addresses, always-valid expressions, sorting, TLS linking, dumping, and evaluation with changing PCs.
