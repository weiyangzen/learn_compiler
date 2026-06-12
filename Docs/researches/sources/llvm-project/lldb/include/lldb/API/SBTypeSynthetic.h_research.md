# Research: sources/llvm-project/lldb/include/lldb/API/SBTypeSynthetic.h

## Purpose
`SBTypeSynthetic` configures synthetic child providers for types. It can refer to a provider class name or provider class code and carries formatter options.

## Important APIs/Data Structures
Methods include validity, `IsClassCode`, `IsClassName`, `GetData`, `SetClassName`, `SetClassCode`, `GetOptions`, `SetOptions`, assignment, equality helpers, `GetSP`, `SetSP`, and `CopyOnWrite_Impl`. It wraps `TypeSyntheticImplSP`.

## Control Flow
Clients configure provider data and options, then install the synthetic in an `SBTypeCategory`. Value rendering invokes the provider for matching types.

## Dependencies
Includes `SBDefines.h`; uses type synthetic implementations and formatter option types.

## Integration Points
Works with type categories, `SBValue::GetSyntheticValue`, `SBValue::GetTypeSynthetic`, and scripted data formatter providers.

## Risks
Provider class/code requires a compatible script runtime. Synthetic children can hide real children, affect performance, or recurse unexpectedly.

## Test/Build Signals
Tests should cover class-name and class-code providers, options, category installation/removal, equality, copy-on-write, and child presentation through `SBValue`.
