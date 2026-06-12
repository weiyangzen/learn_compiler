# Research: sources/llvm-project/compiler-rt/lib/asan_abi/asan_abi_tbd.txt

## Purpose
This text file lists ASan API symbols that are still to be considered or implemented for the stable ABI surface.

## Important APIs/Data Structures
The list includes user hooks, allocation stack queries, shadow mapping, vfork handling, address location/description APIs, accumulated stats, report introspection getters, low-level report emission, report presence, and error report callbacks.

## Control Flow
There is no executable control flow. The file is a planning/export inventory.

## Dependencies
It depends conceptually on existing ASan runtime APIs and the stable ABI design in `asan_abi.h`.

## Integration Points
The symbols overlap with `weak_symbols.txt` and public ASan interfaces used by clients and tests. Future stable ABI expansion would move entries from this list into `asan_abi.h`, `asan_abi.cpp`, and `asan_abi_shim.cpp`.

## Risks
Leaving frequently used public APIs out of the stable ABI can force clients to link against unstable runtime symbols. Adding them later requires careful signature compatibility.

## Test/Build Signals
There is no direct build signal. Progress is visible when listed symbols receive stable ABI declarations, shim forwarding, implementation, and tests.
