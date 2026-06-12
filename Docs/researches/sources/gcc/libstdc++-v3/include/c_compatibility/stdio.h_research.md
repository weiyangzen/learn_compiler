# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdio.h

## Purpose
This header reproduces the C stdio surface under the `<stdio.h>` name for C++ sources by forwarding through `<cstdio>`.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C` it re-exports `FILE`, `fpos_t`, and a broad set of stdio functions including file management, formatted I/O, character I/O, block I/O, positioning, and error-state APIs. The exported list explicitly includes legacy functions such as `gets` when they are present in `<cstdio>`.

## Control Flow
The file includes `<cstdio>` and then adds a large `using std::...` block for the C names when the compatibility namespace is active.

## Dependencies
Its only direct dependency is `<cstdio>`.

## Integration Points
This is the standard compatibility entry point for C++ code that still includes `<stdio.h>`.

## Risks
The wrapper inherits the platform and language-mode behavior of `<cstdio>`, including any deprecations or removals. The explicit `using` list means the exported set is only as accurate as the underlying wrapper; notably, legacy names such as `gets` can be risky because availability differs across standards and hosts.

## Test/Build Signals
Compile tests should confirm the major stdio types and functions are visible after inclusion. Host- and standard-version-specific checks are useful for legacy APIs such as `gets`.
