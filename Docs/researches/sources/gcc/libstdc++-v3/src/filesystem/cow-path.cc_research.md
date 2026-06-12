# Research: sources/gcc/libstdc++-v3/src/filesystem/cow-path.cc

## Purpose
This file is the old-ABI wrapper for filesystem path implementation, recompiling `path.cc` under the copy-on-write ABI.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`
- `#include "path.cc"`

## Control Flow
The file has no standalone control flow. It exists solely to include `path.cc` after forcing the ABI-selection macro.

## Dependencies
- `path.cc`

## Integration Points
- Supplies old-ABI path symbols when the filesystem library is built with dual ABI support.

## Risks
- The real implementation is external to this file, so this wrapper adds no independent safety checks.
- Textual inclusion can complicate debugging and ownership.

## Test/Build Signals
- Build-system conditional inclusion under `ENABLE_DUAL_ABI` is the relevant signal.
- Validation is by successful dual-ABI symbol export/linkage for filesystem path operations.
