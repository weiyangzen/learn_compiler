# Research: sources/llvm-project/lldb/include/lldb/API/SBTypeFilter.h

## Purpose
`SBTypeFilter` configures synthetic child filtering for types. It stores expression paths that select which children should be displayed and formatter option flags.

## Important APIs/Data Structures
Methods include `GetNumberOfExpressionPaths`, `GetExpressionPathAtIndex`, `ReplaceExpressionPathAtIndex`, `AppendExpressionPath`, `Clear`, `GetOptions`, `SetOptions`, equality helpers, `IsEqualTo`, `GetSP`, `SetSP`, and `CopyOnWrite_Impl`. It wraps `TypeFilterImplSP`.

## Control Flow
Clients create or retrieve a filter, add expression paths, set options, and install it in an `SBTypeCategory` for a type-name specifier.

## Dependencies
Includes `SBDefines.h`; uses `SBTypeNameSpecifier`, formatter option types, and private type filter implementation.

## Integration Points
Integrated with type categories and `SBValue` child presentation through LLDB data formatters.

## Risks
Expression paths must match actual value children. Copy-on-write semantics can surprise callers if shared filter entries are modified without cloning.

## Test/Build Signals
Tests should cover append/replace/clear paths, options round-trip, category installation, equality, copy-on-write behavior, and visible child filtering on values.
