# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStl.cpp

## Purpose
Implements MSVC STL string/string_view and comparison-category summary providers plus layout detectors.

## Important APIs/data structures
Defines IsMsvcStlStringType, IsMsvcStlStringViewType, MsvcStlStringSummaryProvider specializations, MsvcStlWStringSummaryProvider, MsvcStlStringViewSummaryProvider specializations, MsvcStlWStringViewSummaryProvider, IsMsvcStlOrdering, and ordering summaries. Important fields include _Mypair._Myval2, _Mysize, _Myres, _Bx._Buf/_Ptr, _Mydata, and _Value.

## Control flow
String extraction reads MSVC's small-string capacity rule, choosing _Buf for short strings and _Ptr for long strings, then delegates to StringBufferSummaryProvider. string_view reads _Mydata/_Mysize. Ordering summaries read _Value and map integer sentinels to less/equivalent/equal/greater/unordered.

## Dependencies
Depends on MsvcStl.h, CxxStringTypes.h, Debugger, FormatEntity, StringPrinter, TypeSummary, ConstString, Status, Stream, ValueObject, and optional/tuple utilities.

## Integration points
Central MSVC formatter implementation for string-like and ordering types, with declarations consumed by MsvcStl.h registration.

## Risks
The UTF32 byte-size helper returns 3, which is suspicious for UTF-32 and could affect MSVC u32string sizing. MSVC layout fields and small-string thresholds are version-sensitive.

## Test/build signals
No local tests. Validate short/long strings for char, char8_t, char16_t, char32_t, wchar_t, string_view variants, missing field behavior, and all comparison category values.
