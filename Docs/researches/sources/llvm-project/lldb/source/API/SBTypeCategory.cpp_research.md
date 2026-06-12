# Research: sources/llvm-project/lldb/source/API/SBTypeCategory.cpp

## Purpose

`SBTypeCategory.cpp` implements public access to LLDB data-formatter categories. Categories group type formats, summaries, filters, synthetics, language restrictions, and enabled/default state for debugger value presentation.

## Important APIs and Data Structures

- `SBTypeCategory` stores a `TypeCategoryImplSP`.
- Category metadata APIs include `GetEnabled()`, `SetEnabled()`, `GetName()`, language enumeration/addition, and `IsDefaultCategory()`.
- Count and lookup APIs cover formats, summaries, filters, and synthetics by index or `SBTypeNameSpecifier`.
- Mutation APIs include `AddTypeFormat()`, `DeleteTypeFormat()`, `AddTypeSummary()`, `DeleteTypeSummary()`, `AddTypeFilter()`, `DeleteTypeFilter()`, `AddTypeSynthetic()`, and `DeleteTypeSynthetic()`.
- Helper wrappers include `SBTypeFormat`, `SBTypeSummary`, `SBTypeFilter`, `SBTypeSynthetic`, and `SBTypeNameSpecifier`.

## Control Flow

Methods validate the category pointer, then delegate to `TypeCategoryImpl`. Add methods extract impl shared pointers from SB formatter wrappers and register them under the supplied type-name specifier. Summary and synthetic addition may call the debugger's script interpreter to materialize script-backed implementations. Description output prints the category description.

## Dependencies

The file depends on SB formatter wrappers, `Debugger`, `CommandInterpreter`, `ScriptInterpreter`, and `DataVisualization` formatter implementation classes. It uses LLDB instrumentation throughout.

## Integration Points

Type categories are the public management surface for LLDB's data formatter subsystem. They connect debugger settings and scripting support to value rendering performed by `SBValue`, command-line expression results, and synthetic children providers.

## Risks

Formatter registration can fail when wrappers are invalid or script interpreters cannot create backing implementations. Enabled state and category ordering affect user-visible formatting globally. Equality compares shared implementation identity, not semantic content. Language restrictions must match formatter lookup semantics or category entries may not apply.

## Test/Build Signals

Tests should add, retrieve, enumerate, and delete each formatter kind; verify language filters and enabled state; and exercise script-backed summaries/synthetics. Build signals include compatibility with `TypeCategoryImpl` and script-interpreter formatter creation APIs.
