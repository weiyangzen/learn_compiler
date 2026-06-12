# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFASTParser.cpp

## Purpose
Implements shared utility methods for DWARF AST parsers. These helpers are independent of a specific AST backend but support array metadata extraction, type-reference resolution, and DWARF access-control translation.

## Important APIs/data structures
`DWARFASTParser::ParseChildArrayInfo` returns optional `SymbolFile::ArrayInfo` from child `DW_TAG_subrange_type` DIEs. `GetTypeForDIE` resolves a DIE's `DW_AT_type` reference through `SymbolFileDWARF::ResolveTypeUID`. `GetAccessTypeFromDWARF` maps DWARF `DW_ACCESS_*` constants to LLDB `AccessType` values.

## Control flow
`ParseChildArrayInfo` scans child DIEs, filters to subrange tags, extracts attributes, and derives element counts from `DW_AT_count` or from `DW_AT_lower_bound`/`DW_AT_upper_bound`. If `DW_AT_count` references a variable DIE and an execution context is available, it attempts to evaluate the variable in the current frame through `GetValueForVariableExpressionPath`. It records bit/byte strides and appends each dimension's optional element count to `element_orders`.

`GetTypeForDIE` validates the DIE, obtains its owning `SymbolFileDWARF`, scans attributes for `DW_AT_type`, and resolves the referenced type UID. Access translation is a direct switch with `eAccessNone` fallback.

## Dependencies
The file depends on DWARF DIE/attribute/form-value classes, `SymbolFileDWARF`, LLDB `SymbolFile::ArrayInfo`, `ExecutionContext`, `StackFrame`, `ValueObject`, status handling, and LLVM DWARF constants.

## Integration points
Concrete AST parsers such as the Clang DWARF AST parser can reuse these helpers while implementing backend-specific type/function/declaration creation. Dynamic array count evaluation integrates DWARF metadata with live execution frames.

## Risks
Dynamic `DW_AT_count` evaluation depends on variable names and current frame context; missing context or failed expression lookup leaves counts unknown. Upper/lower-bound arithmetic assumes unsigned values and only computes counts when upper is at least lower. `GetTypeForDIE` returns the first `DW_AT_type` and ignores malformed duplicate attributes.

## Test/build signals
Tests should cover fixed counts, dynamic count references with and without execution context, upper/lower bound counts, stride attributes, missing/empty attributes, type-reference resolution, and all access-control mappings.
