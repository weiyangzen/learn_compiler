# Research: sources/gperf/src/bool-array.h

## Purpose
`bool-array.h` defines `Bool_Array`, a specialized fixed-size boolean lookup structure optimized for sparse writes and very frequent clears. Instead of clearing the entire array on reset, it advances an iteration counter and interprets matching bytes as set bits.

## Important APIs/Data Structures
The public API is `Bool_Array(unsigned int size)`, `~Bool_Array()`, `clear()`, and `set_bit(unsigned int index)`.
The state is `_size`, `_iteration_number`, and `_storage_array`, where each slot records the last iteration in which the bit was set.
When `__OPTIMIZE__` is defined, the header includes `bool-array.icc` inline for performance.

## Control Flow
The runtime model is simple: `clear()` bumps the iteration number instead of zeroing the full storage, and `set_bit()` compares the stored iteration for an index with the current iteration to determine whether the bit was already set. If optimized builds are enabled, these operations are inlined at the call site.

## Dependencies
The optimized path includes `<stdio.h>`, `<string.h>`, `options.h`, and `bool-array.icc`. The non-inline pieces are completed in `bool-array.cc`.

## Integration Points
This structure is meant for algorithmic inner loops where repeated global clears would otherwise dominate runtime.
The design explicitly complements the option system’s debug output and the source-set’s broader emphasis on compact custom data structures (`ArrayList`, `Hash_Table`, and linked keyword lists).

## Risks
The representation uses `unsigned char` iteration numbers, so rollover must be handled correctly to avoid stale bits appearing set after enough clears.
The fixed-size design places responsibility on callers to pick an adequate size up front and stay within bounds.
Performance-sensitive inline behavior differs between optimized and non-optimized builds.

## Test/Build Signals
The file itself documents the motivating workload characteristics, which acts as a performance-oriented test signal: heavy `clear()` usage should remain cheap.
Verifying correct behavior across many clear/set cycles is more important than simple single-use correctness for this structure.
