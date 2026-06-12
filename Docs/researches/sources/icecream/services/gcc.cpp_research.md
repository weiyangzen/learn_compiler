# Research: sources/icecream/services/gcc.cpp

## Purpose
`gcc.cpp` carries GCC-derived heuristics for choosing garbage-collector tuning values from a memory limit. Icecream can use these values when shaping compiler process behavior on remote nodes.

## Important APIs/Data Structures
- `ggc_min_expand_heuristic(unsigned int mem_limit)` computes a percentage for `GGC_MIN_EXPAND`.
- `ggc_min_heapsize_heuristic(unsigned int mem_limit)` computes a heap-size floor in kilobytes for `GGC_MIN_HEAPSIZE`.

## Control Flow
- `ggc_min_expand_heuristic()` scales memory to a `30%` to `100%` range, saturating at 1 GiB.
- `ggc_min_heapsize_heuristic()` uses `RAM/8`, clamps it to `4M..128M`, then converts to KiB.

## Dependencies
- Only `<algorithm>` for `std::min` and `std::max`.

## Integration Points
- `platform.h` re-exports these functions with the general platform helpers.
- Any compiler-launch code can call them to derive environment variables or command-line tuning.

## Risks
- The heuristics are frozen snapshots of GCC logic; if upstream compiler behavior changes, Icecream may tune too aggressively or too conservatively.
- The units are implicit: callers need to supply the expected memory unit or results will be wrong.

## Test/Build Signals
- No direct tests are present in the listed subset.
- Build coverage is simple: the functions are standalone and only require successful compilation and linkage.
