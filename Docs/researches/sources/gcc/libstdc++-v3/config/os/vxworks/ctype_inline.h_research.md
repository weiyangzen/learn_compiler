# Research: sources/gcc/libstdc++-v3/config/os/vxworks/ctype_inline.h

## Purpose
This header provides inline `std::ctype<char>` classification and scanning for VxWorks, with separate implementations for legacy kernel builds and newer/RTP environments. It mirrors the same platform split used by the VxWorks `ctype_base` and constructor code.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const`
- `ctype<char>::is(const char*, const char*, mask*) const`
- `ctype<char>::scan_is(mask, const char*, const char*) const`
- `ctype<char>::scan_not(mask, const char*, const char*) const`
- Legacy builds read the global `__ctype` table; newer builds call `_Getpctype()` to obtain the active table.

## Control Flow
- Compile-time branching picks the legacy or modern implementation.
- In the legacy path, every index uses `static_cast<unsigned char>`, matching the unsigned-byte table layout.
- In the modern path, indexing uses `static_cast<int>(__c)` or `static_cast<int>(*__low)`, with `_Getpctype()` called repeatedly inside loops instead of caching the pointer locally.

## Dependencies
- Includes `<_vxworks-versions.h>` for branch selection.
- Depends on either `__ctype` or `_Getpctype()` and on the mask definitions from `vxworks/ctype_base.h`.
- Included by the locale implementation after the `std::ctype<char>` class is declared.

## Integration Points
- Works with `vxworks/ctype_configure_char.cc`, which selects the matching table source for facet construction.
- Used by any libstdc++ code path that classifies or scans bytes through the `ctype<char>` facet on VxWorks.

## Risks
- The modern branch indexes `_Getpctype()` with `static_cast<int>(char)` rather than `unsigned char`, so signed negative bytes could produce out-of-range table access if the underlying API expects unsigned indexing.
- Repeated `_Getpctype()` calls inside loops may be harmless, but they assume the returned pointer is stable and cheap to obtain.
- The dual implementation increases maintenance risk because fixes must be validated in both branches.

## Test / Build Signals
- Build-time signal requires compiling both branch families successfully.
- Runtime signal should include tests with bytes above `0x7f` on newer VxWorks paths to catch signedness-sensitive indexing issues.
- Locale and stream tests remain the primary indirect validation of these inline helpers.
