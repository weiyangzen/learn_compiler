# Research: sources/llvm-project/lldb/include/lldb/API/SBTypeCategory.h

## Purpose
`SBTypeCategory` exposes a formatter category: a named, enableable grouping of type formats, summaries, filters, synthetics, and language restrictions.

## Important APIs/Data Structures
Methods include `GetEnabled`, `SetEnabled`, `GetName`, language enumeration/addition, counts for formats/summaries/filters/synthetics, indexed type-name specifier access, lookup by `SBTypeNameSpecifier`, indexed formatter access, add/delete methods for each formatter kind, equality, `IsDefaultCategory`, and internal `GetSP`/`SetSP`. It wraps `TypeCategoryImplSP`.

## Control Flow
Clients obtain categories from debugger formatter APIs, enable/disable them, add formatter entries, and query entries by type specifier or index.

## Dependencies
Includes `SBDefines.h`; uses `SBTypeNameSpecifier`, `SBTypeFormat`, `SBTypeSummary`, `SBTypeFilter`, `SBTypeSynthetic`, and language enums.

## Integration Points
Integrated with data formatter management, `SBValue` rendering, and debugger category configuration.

## Risks
Category order and enabled state affect value display globally. Type-name specifier matching can be exact or regex-like depending on specifier configuration.

## Test/Build Signals
Tests should cover adding/removing all formatter kinds, language filtering, enabled/default category behavior, indexed retrieval, equality, and value rendering changes.
