# Research: sources/icecream/services/ncpus.h

## Purpose
`ncpus.h` is the C-compatible declaration point for CPU-count detection.

## Important APIs/Data Structures
- `dcc_ncpus(int *)` returns a status code and writes the detected CPU count through an out-parameter.
- `extern "C"` guards keep linkage stable for C++ callers.

## Control Flow
- The header has no runtime flow; it exists to let both C and C++ code call the implementation in `ncpus.c`.

## Dependencies
- None beyond the including translation unit.

## Integration Points
- Service-layer code can include this header directly without needing a C wrapper.
- The pairing with `ncpus.c` is straightforward and isolated.

## Risks
- The out-parameter API is low-level and easy to misuse if callers ignore the return code.

## Test/Build Signals
- Build success across mixed C and C++ compilation is the key signal here.
- No listed test fixture exercises the declaration directly.
