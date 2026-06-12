# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxAtomic.cpp

## Purpose
Implements libc++ std::atomic summary and synthetic child support across old and new libc++ atomic layouts.

## Important APIs/data structures
Defines GetLibCxxAtomicValue, LibCxxAtomicSummaryProvider, LibcxxStdAtomicSyntheticFrontEnd, LibcxxAtomicSyntheticFrontEndCreator, and IsLibCxxAtomic. The key child names are __a_ and nested __a_value.

## Control flow
GetLibCxxAtomicValue takes the non-synthetic value, finds __a_, and returns __a_value when present or __a_ for the older layout. The summary asks that value for its own summary. The synthetic frontend caches the real child on Update and exposes a single Value child.

## Dependencies
Depends on LibCxxAtomic.h, FormattersHelpers, TypeSynthetic conventions through the header, ValueObject, Stream/TypeSummary, and LLVM ErrorExtras.

## Integration points
Registered for libc++ atomic types so atomics display their stored value rather than implementation wrapper layers.

## Risks
Only handles layouts with __a_ and optional __a_value. If libc++ changes the wrapper hierarchy, summary and synthetic children disappear. Summary delegation also depends on the underlying T type having a usable summary.

## Test/build signals
No local tests. Validate by inspecting std::atomic<T> for scalar and summary-producing T values under old/new libc++ layouts, plus empty/error debug-info cases.
