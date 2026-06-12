# Research: sources/llvm-project/lldb/include/lldb/API/SBTypeNameSpecifier.h

## Purpose
`SBTypeNameSpecifier` identifies formatter target types either by name, type object, and/or match mode. It is the key used to map formats, summaries, filters, and synthetics in categories.

## Important APIs/Data Structures
Constructors accept C strings, regex flag, `SBType`, and `FormatterMatchType`. Methods include validity, `GetName`, `GetType`, `GetMatchType`, `IsRegex`, assignment, equality helpers, `GetSP`, and `SetSP`. It wraps `TypeNameSpecifierImplSP`.

## Control Flow
Clients create specifiers and use them with `SBTypeCategory` add/delete/lookup APIs. Categories later apply specifiers during value formatting.

## Dependencies
Includes `SBDefines.h`; uses `SBType` and formatter match enums.

## Integration Points
Central to all formatter category APIs: type formats, summaries, filters, and synthetics.

## Risks
Regex and exact match behavior differs. Specifiers based on `SBType` may behave differently from name-only specifiers if debug info or typedefs vary.

## Test/Build Signals
Tests should cover name, regex, type-backed, and match-type constructors; equality; category lookup; and formatter application to typedef/canonical types.
