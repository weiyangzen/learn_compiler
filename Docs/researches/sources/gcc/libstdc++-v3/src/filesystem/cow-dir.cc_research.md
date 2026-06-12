# Research: sources/gcc/libstdc++-v3/src/filesystem/cow-dir.cc

## Purpose
This file is the old-ABI wrapper for the experimental/filesystem directory iterator implementation. It recompiles `dir.cc` with `_GLIBCXX_USE_CXX11_ABI` forced to `0`.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`
- `#include "dir.cc"`

## Control Flow
There is no independent runtime logic. The file's role is build-time textual inclusion so the `dir.cc` implementation is emitted for the copy-on-write string/path ABI.

## Dependencies
- `dir.cc`

## Integration Points
- Supplies old-ABI filesystem directory symbols when dual ABI is enabled by the filesystem makefiles.

## Risks
- Wrapper-only file; correctness depends fully on `dir.cc` remaining ABI-parameterizable.
- Inclusion-based duplication can make symbol provenance less obvious.

## Test/Build Signals
- Presence in `cxx11_abi_sources` under `ENABLE_DUAL_ABI` is the main build signal.
- Verification is by old-ABI filesystem symbol availability and successful dual-ABI linking.
