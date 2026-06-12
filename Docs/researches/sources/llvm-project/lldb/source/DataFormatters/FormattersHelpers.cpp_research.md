# Research: sources/llvm-project/lldb/source/DataFormatters/FormattersHelpers.cpp

## Purpose

`FormattersHelpers.cpp` provides convenience helpers for registering common formatter kinds and for implementing common summary behavior. It reduces boilerplate for adding formats, summaries, C++ callbacks, synthetics, filters, array/pointer address extraction, smart-pointer summaries, and container size summaries.

## Important APIs and Data Structures

- `AddFormat()`, `AddSummary()`, `AddStringSummary()`, `AddOneLineSummary()`, `AddCXXSummary()`, `AddCXXSynthetic()`, and `AddFilter()` create formatter objects and add them to a `TypeCategoryImpl`.
- `ExtractIndexFromString()` parses bracketed child names such as `[3]`.
- `GetArrayAddressOrPointerValue()` returns an `Address` for pointer or array value data.
- `DumpCxxSmartPtrPointerSummary()` prints `nullptr`, pointee summary, or fallback pointer value.
- `ContainerSizeSummaryProvider()` formats `size=${svar%#}` through `FormatEntity`.

## Control Flow

Registration helpers choose exact or regex `FormatterMatchType` based on a boolean and forward the constructed formatter object to the category. Filter registration adds each child expression path before installing the filter. `ExtractIndexFromString()` requires a leading bracket and uses `strtoul`, rejecting missing numbers and overflow. Array/pointer address extraction selects pointer value or address-of-array and wraps file addresses with the module section list.

## Dependencies

The file depends on `TypeCategoryImpl`, `TypeFormatImpl`, `TypeSummaryImpl`, `TypeSynthetic`, `TypeFilterImpl`, `FormatEntity`, `Module`, `Target`, `Thread`, `StackFrame`, `RegularExpression`, `ValueObject`, `Address`, and `Stream`.

## Integration Points

`FormatManager` and language plugins use these helpers while installing built-in and language-specific formatters. Summary providers are directly used by C++ container and smart-pointer formatters.

## Risks

`GetArrayAddressOrPointerValue()` assumes file addresses can be resolved with `valobj.GetModule()->GetSectionList()`, so missing module state can fail. `ExtractIndexFromString()` does not require a closing bracket, so callers must treat it as a permissive parser. Smart-pointer summaries silently return without output if dereference fails. Helper defaults for regex/exact matching must match caller expectations.

## Test/Build Signals

Build signals include DataFormatters and language formatter code compiling. Runtime signals include helper-installed formatters appearing in categories, exact and regex match behavior, synthetic/filter child paths, parsed synthetic child indices, smart pointer summary output, and container size summaries.
