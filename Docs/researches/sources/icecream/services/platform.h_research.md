# Research: sources/icecream/services/platform.h

## Purpose
`platform.h` is the declaration hub for platform identification and GCC heap-tuning heuristics used by the service layer.

## Important APIs/Data Structures
- `determine_platform()` returns the canonical platform string.
- `ggc_min_expand_heuristic()` and `ggc_min_heapsize_heuristic()` are declared here even though their implementation lives in `gcc.cpp`.

## Control Flow
- The header does not implement runtime flow; it groups these related platform/compiler-tuning helpers under one interface.

## Dependencies
- C++ `std::string`.

## Integration Points
- `job.cpp` includes this header to default compile-job target platform.
- Code that tunes GCC memory behavior can include this header without caring that the implementation is split across `platform.cpp` and `gcc.cpp`.

## Risks
- The mixed ownership of declarations can obscure where behavior actually lives.
- Any change to the canonical platform string format can affect remote environment matching.

## Test/Build Signals
- The main signal is successful linking of both `platform.cpp` and `gcc.cpp`.
- No listed direct tests target the header.
