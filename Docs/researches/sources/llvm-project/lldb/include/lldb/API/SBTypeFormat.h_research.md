# Research: sources/llvm-project/lldb/include/lldb/API/SBTypeFormat.h

## Purpose
`SBTypeFormat` configures scalar/value display format for a type. It binds an LLDB format enum and optional type name to formatter options.

## Important APIs/Data Structures
APIs include validity, `GetFormat`, `GetTypeName`, `GetOptions`, `SetFormat`, `SetTypeName`, `SetOptions`, assignment, equality helpers, `IsEqualTo`, `GetSP`, `SetSP`, and `CopyOnWrite_Impl`. It wraps `TypeFormatImplSP`.

## Control Flow
Clients construct or obtain a format, configure format/type/options, then add it to an `SBTypeCategory` for matching values.

## Dependencies
Includes `SBDefines.h`; uses formatter options, `lldb::Format`, and private type format implementation.

## Integration Points
Used by type categories and `SBValue::GetTypeFormat`/value rendering.

## Risks
Display format changes can be global and type-name matching can affect many values. Copy-on-write behavior must preserve shared formatter entries until mutation.

## Test/Build Signals
Tests should cover format enum round-trips, type-name setting, options, category add/delete, equality, copy-on-write, and value display output.
