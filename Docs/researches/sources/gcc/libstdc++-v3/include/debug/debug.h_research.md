# Research: sources/gcc/libstdc++-v3/include/debug/debug.h

## Purpose
This header is the central macro switch for libstdc++ debug mode. It defines the public debug namespaces and maps high-level precondition macros either to no-ops or to real debug verifiers.

## Important APIs/Data Structures
It declares `std::__debug` and `__gnu_debug`, forward-declares `_Safe_iterator`, and defines the `__glibcxx_requires_*` family for ranges, ordering, partitioning, heaps, strings, and irreflexive predicates. In debug hosted builds those macros route to `_GLIBCXX_DEBUG_VERIFY` and the specific `__glibcxx_check_*` helpers from `debug/macros.h`.

## Control Flow
The file first includes `debug/assertions.h`, then declares the debug namespaces. If debug mode is not active or the build is not hosted, all of the `__glibcxx_requires_*` macros collapse to no-ops. Otherwise it includes `debug/macros.h`, maps each high-level requirement macro to a checking macro, and finally includes `debug/functions.h` so the helpers used by those macros are available.

## Dependencies
Direct dependencies are `debug/assertions.h`, `debug/macros.h`, and `debug/functions.h`.

## Integration Points
This is the main gateway header for algorithm and container code that wants optional debug checking without hard-coding specific helper implementations. It ties together the assertion layer, the check macro layer, and the helper-function layer.

## Risks
The whole interface is macro-driven, so inclusion order matters. Debug behavior also depends on `_GLIBCXX_DEBUG`, `_GLIBCXX_HOSTED`, and some language-version branches, meaning a build can silently lose checking if those knobs are wrong.

## Test/Build Signals
Compile tests should confirm the `__glibcxx_requires_*` macros expand appropriately in release and debug builds. Integration tests with debug containers and algorithms are the practical signal that the macro mapping is wired correctly.
