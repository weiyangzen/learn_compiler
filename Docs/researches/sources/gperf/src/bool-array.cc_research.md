# Research: sources/gperf/src/bool-array.cc

## Purpose
`bool-array.cc` supplies the out-of-line pieces of `Bool_Array`, a sparse-friendly bitset optimized for frequent clears by using iteration numbers instead of zeroing the full array on every reset.

## Important APIs/Data Structures
The implemented member here is `Bool_Array::~Bool_Array()`. The constructor, `clear()`, and `set_bit()` live in the inline companion file included through the header.
The core state is `_size`, `_iteration_number`, and `_storage_array`, where each byte stores the iteration in which a bit was last set.

## Control Flow
Destruction optionally prints diagnostics when `option[DEBUG]` is set, then frees the backing array with `delete[]`. When optimization is disabled, the file also pulls in non-inline definitions from `bool-array.icc`.

## Dependencies
It includes `config.h`, `bool-array.h`, `<stdio.h>`, `<string.h>`, and `options.h`. The debug path depends on the global `option` object.

## Integration Points
Algorithm code can use `Bool_Array` for high-frequency set/clear cycles without paying full memset cost on every clear.
The debug dump integrates with the program-wide option system rather than a local logging mechanism.

## Risks
The class’s correctness relies on iteration-number rollover behavior implemented in the inline companion; this file shows only the destruction side, so debugging sparse-state issues requires understanding both halves together.
The destructor’s debug print accesses global option state late in object lifetime, which is safe only if the option system outlives these arrays.

## Test/Build Signals
Successful construction/destruction without leaks is the local build signal.
Running with the debug option enabled provides an observable trace of array size and iteration state, which helps verify that the structure is being exercised as intended.
