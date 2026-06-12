# Research: sources/gcc/libstdc++-v3/include/precompiled/extc++.h

## Purpose
This file defines a precompiled-header aggregation unit for GNU extension headers (`ext/*`) and policy-based data structures, layered on top of the standard library precompiled header.

## Important APIs/Data Structures
- No functions or classes are defined directly.
- Key structural behavior:
  - includes either `bits/stdtr1c++.h` or `bits/stdc++.h` depending on language version
  - adds GNU extension headers such as allocators, ropes, `pb_ds`, and optional iconv-backed facilities

## Control Flow
There is no run-time logic. The file’s behavior is entirely conditional inclusion:
1. Pick the standard precompiled header base according to `__cplusplus`.
2. Add always-on extension headers.
3. If hosted mode is enabled, add larger extension families such as `ext/algorithm`, allocator variants, `rope`, and `pb_ds`.
4. If iconv support exists, add codecvt/filebuf specializations.

## Dependencies
- Depends on the standard precompiled header files plus many `ext/*` headers.
- Conditioned by `__cplusplus`, `_GLIBCXX_HOSTED`, and `_GLIBCXX_HAVE_ICONV`.

## Integration Points
- Used to speed compilation for codebases relying heavily on GNU libstdc++ extensions.
- Bridges ordinary standard library aggregation with nonstandard extension APIs and policy-based containers.

## Risks
- Very broad inclusion increases compilation memory footprint and can expose many macros/types unexpectedly.
- Because it is an implementation file for PCH use, consumers may accidentally depend on transitive includes rather than explicit headers.

## Test/Build Signals
- This file is meaningful mainly in builds that generate or consume precompiled headers.
- Hosted-mode and iconv feature toggles materially change the visible API set.
- Validation should focus on successful PCH generation across language standards and hosted/freestanding configurations.
