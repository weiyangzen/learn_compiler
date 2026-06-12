# Research: sources/gcc/libstdc++-v3/include/debug/assertions.h

## Purpose
This header is a low-level switchboard for libstdc++ debug assertions. It gives the rest of the library a uniform macro vocabulary that either compiles to simple assertions, richer debug-mode checks, or nothing.

## Important APIs/Data Structures
The main API is macro-based: `__glibcxx_requires_non_empty_range`, `__glibcxx_requires_subscript`, `__glibcxx_requires_nonempty`, `_GLIBCXX_DEBUG_ASSERT`, `_GLIBCXX_DEBUG_PEDASSERT`, and `_GLIBCXX_DEBUG_ONLY`. In non-debug mode the `__glibcxx_requires_*` macros reduce to `__glibcxx_assert` calls; in debug mode they delegate to the more descriptive `__glibcxx_check_*` macros.

## Control Flow
The file includes `<bits/c++config.h>`, branches first on `_GLIBCXX_DEBUG`, and then separately on `_GLIBCXX_DEBUG && _GLIBCXX_HOSTED`. Non-debug builds keep only the light assertion forms. Debug hosted builds enable real assertion macros and optional pedantic assertions when `_GLIBCXX_DEBUG_PEDANTIC` is defined.

## Dependencies
Its direct dependency is `<bits/c++config.h>`. The debug-mode branches expect `__glibcxx_check_*` macros to exist elsewhere.

## Integration Points
This file is included by `debug/debug.h` and, through that, by the rest of libstdc++ debug wrappers. It is one of the first places where build-mode policy is encoded.

## Risks
Because the interface is macro-only, incorrect inclusion order or missing companion debug macros can degrade diagnostics silently. Behavior also changes sharply between hosted and non-hosted builds, so test coverage needs both modes if they matter.

## Test/Build Signals
Compile tests should verify macro expansion behavior in release, debug, and debug-pedantic configurations. Runtime signals come from whether failures become plain assertions or richer debug-mode reports.
