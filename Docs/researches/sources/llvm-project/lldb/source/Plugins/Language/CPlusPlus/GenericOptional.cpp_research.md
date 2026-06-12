# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/GenericOptional.cpp

## Purpose
Implements generic std::optional summary and synthetic value extraction for libc++, libstdc++, and MSVC STL.

## Important APIs/data structures
Defines GenericOptionalSummaryProvider, GenericOptionalFrontend, LibStdcppOptionalSyntheticFrontEndCreator, LibcxxOptionalSyntheticFrontEndCreator, IsMsvcStlOptional, and MsvcStlOptionalSyntheticFrontEndCreator. Important state is m_has_value and the StdLib selector.

## Control flow
Update reads the engaged flag from __engaged_, _M_payload._M_engaged, or _Has_value. CalculateNumChildren exposes one child only when engaged. GetChildAtIndex walks each implementation's payload/union path, clones the active object as Value, and maps $$dereference$$ to child zero.

## Dependencies
Depends on Generic.h, LibCxx.h, LibStdcpp.h, MsvcStl.h, TypeSystemClang, FormattersHelpers, Target, and LLVM ErrorExtras.

## Integration points
Used by all three standard-library formatter sets to present optional as either no children or one Value child, while the summary reports Has Value=true/false.

## Risks
Optional layout differs across library versions and anonymous unions may require parent/child index workarounds. If the engaged flag is missing or stale, LLDB may hide a real value or expose invalid storage.

## Test/build signals
No tests in file. Runtime validation should cover engaged/disengaged optionals across libc++, libstdc++, and MSVC, including primitive and non-trivial contained types.
