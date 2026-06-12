# Research: sources/llvm-project/lldb/source/API/SBTypeNameSpecifier.cpp

## Purpose

`SBTypeNameSpecifier.cpp` implements public formatter match keys. A specifier describes either a type name string or an `SBType` plus a formatter match mode, including regex and exact-name behavior.

## Important APIs and Data Structures

- `SBTypeNameSpecifier` stores a `TypeNameSpecifierImplSP`.
- Constructors accept a name plus regex flag, a name plus `FormatterMatchType`, or an `SBType`.
- APIs include `GetName()`, `GetType()`, `GetMatchType()`, `IsRegex()`, `GetDescription()`, `IsEqualTo()`, and pointer-identity equality.
- `GetSP()` and `SetSP()` expose the private specifier implementation to formatter-category code.

## Control Flow

Construction packages the requested name/type and match mode into a private specifier. Getters validate the wrapper and return either the private name, wrapped type, or match enum. `IsRegex()` derives from the match type. Description and semantic equality delegate to the private specifier implementation.

## Dependencies

The file depends on `SBTypeNameSpecifier`, `SBType`, `SBStream`, `DataVisualization` specifier implementations, formatter match enums, and instrumentation.

## Integration Points

Type-name specifiers are used by `SBTypeCategory` to register and retrieve formats, summaries, filters, and synthetics. They are the public bridge between user-supplied type matching rules and the private formatter lookup tables.

## Risks

Regex and exact matching have different lookup semantics; incorrect match type selection can make formatters too broad or ineffective. Type-backed specifiers depend on the validity and lifetime of the underlying type implementation. Pointer equality does not imply semantic equality and vice versa.

## Test/Build Signals

Tests should cover exact-name, regex, and type-backed specifiers; description output; semantic equality; and registration/retrieval through categories. Build signals include compatibility with `TypeNameSpecifierImpl` constructors and match-type enums.
