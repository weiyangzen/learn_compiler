# Research: sources/llvm-project/lldb/include/lldb/API/SBAddressRange.h

## Purpose
`SBAddressRange` is the public wrapper for a contiguous address range. It pairs a base `SBAddress` with a byte size for debug-info and process-memory APIs.

## Important APIs and Data Structures
The class provides constructors, assignment, `Clear`, `IsValid`, `GetBaseAddress`, `GetByteSize`, equality operators, and `GetDescription`. Private storage is an `AddressRangeUP` opaque pointer.

## Control Flow
Clients construct a range from an address and size, validate it, then pass it to APIs or query/describe it. Implementation delegates to `lldb_private::AddressRange`.

## Dependencies
The header includes `SBDefines.h` and references `SBAddress`, `SBStream`, and `SBTarget`. It forward-declares `lldb_private::AddressRange`.

## Integration Points
Friend classes include `SBAddressRangeList`, `SBBlock`, `SBFunction`, and `SBProcess`, reflecting use in lexical block ranges, function ranges, and memory operations.

## Risks
A valid base with zero size is invalid by contract. Descriptions require target context to render load addresses correctly. Copy behavior must preserve opaque ownership.

## Test/Build Signals
Tests should create valid and invalid ranges, compare ranges, clear them, and format descriptions against a target. Header compile and API binding generation are core build checks.
