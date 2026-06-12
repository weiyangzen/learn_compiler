# Research: sources/llvm-project/libc/src/wctype/wctype.cpp

## Purpose
Implements `wctype`, which maps property names to wide-character classification descriptors.

## Important APIs/Data Structures
Primary callable(s): `wctype_t wctype(const char *property)`.

## Control Flow
Delegates the property string to `internal::wctype` and returns the resulting `wctype_t` descriptor.

## Dependencies
Includes: `src/wctype/wctype.h`, `hdr/types/wctype_t.h`, `src/__support/common.h`, `src/__support/wctype_impl.h`.

## Integration Points
Provides descriptors consumed by `iswctype.cpp`; both are registered by the wctype CMake file.

## Risks
String property spelling and unsupported property handling must match the support implementation and libc expectations.

## Test/Build Signals
Tests should cover recognized property names, null or unsupported names where allowed by support behavior, and round trips through `iswctype`.
