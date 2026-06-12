# Research: sources/gcc/libstdc++-v3/include/precompiled/stdc++.h

## Purpose
This header is the main libstdc++ precompiled-header aggregation unit for standard C and C++ library headers across multiple language standards.

## Important APIs/Data Structures
- No direct functions or classes are introduced.
- The file is a curated include list gated by:
  - `__cplusplus` version levels
  - `_GLIBCXX_HOSTED`
  - feature test macro `__cpp_impl_coroutine`
- It includes core headers first and then hosted-only headers such as containers, I/O, threading, filesystem, and newer library facilities.

## Control Flow
There is no run-time control flow. Inclusion proceeds through layered conditional compilation:
1. Always include a baseline C and C++ header set.
2. Add standard-version-specific headers for C++11, C++17, C++20, C++23+, and even post-C++23 staging headers.
3. If `_GLIBCXX_HOSTED` is true, include the hosted library surface, again partitioned by language version.

## Dependencies
- Depends on most of the standard library header tree.
- Conditional dependencies are driven by language level and hosted mode.

## Integration Points
- Commonly used by developers as a convenience include, and by build systems generating precompiled headers.
- Serves as the base include for `stdtr1c++.h` and indirectly for `extc++.h`.

## Risks
- Encourages overbroad transitive inclusion and can hide missing direct includes in downstream code.
- The file carries forward experimental or future-facing headers behind language-version checks, so header availability depends heavily on compiler mode.
- It omits some commented-out headers such as `<execution>`, which means users might incorrectly assume full standard aggregation.

## Test/Build Signals
- Best validated by building PCHs under multiple `-std=` modes.
- Hosted/freestanding differences are significant and should be tested explicitly.
- Because this is an implementation include list, breakage usually appears as compile failures rather than runtime bugs.
