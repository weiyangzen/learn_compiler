# Research: sources/gcc/libstdc++-v3/src/filesystem/cow-ops.cc

## Purpose
This file is the old-ABI wrapper for filesystem operations implementation, recompiling `ops.cc` with `_GLIBCXX_USE_CXX11_ABI` set to `0`.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`
- `#include "ops.cc"`

## Control Flow
No local runtime logic exists. The file forces the included implementation to emit symbols for the legacy ABI.

## Dependencies
- `ops.cc`

## Integration Points
- Added to the filesystem source list only for dual-ABI builds, providing legacy symbols for filesystem operations.

## Risks
- The actual algorithmic content is in `ops.cc`, which is outside the listed-file scope here.
- Wrapper/inclusion techniques increase maintenance coupling.

## Test/Build Signals
- Main signal is inclusion in the generated source list when dual ABI is enabled.
- Validation is successful old-ABI symbol generation and linkage.
