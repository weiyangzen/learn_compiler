# Research: sources/gcc/libstdc++-v3/src/c++17/cow-fs_ops.cc

## Purpose
Dual-ABI wrapper for the filesystem operations implementation. It recompiles `fs_ops.cc` with the old copy-on-write string ABI so legacy consumers still receive the out-of-line `std::filesystem` operations symbols.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`: ABI switch to the legacy string representation.
- `#include "fs_ops.cc"`: shared-source inclusion model that avoids maintaining a separate old-ABI implementation file.

## Control Flow
- The wrapper has no unique runtime path.
- At compile time it includes `fs_ops.cc` under old-ABI settings, causing the operation functions defined there to be emitted for the legacy ABI.
- The actual control flow of filesystem operations remains entirely inside `fs_ops.cc`; this file only changes ABI context.

## Dependencies
- Directly depends on `fs_ops.cc`.
- Included by the C++17 build only for dual-ABI configurations.
- Indirect dependencies are inherited from the shared filesystem operations source.

## Integration Points
- Works alongside `cow-fs_dir.cc` and `cow-fs_path.cc` to provide full old-ABI filesystem coverage.
- Controlled by the `extra_fs_sources` logic in `src/c++17/Makefile.am`.

## Risks
- Because the implementation is shared by textual inclusion, ABI-sensitive headers or macros inside `fs_ops.cc` can have different effects under this wrapper than under the new-ABI build.
- Stale build dependencies would be especially dangerous here because runtime behavior between ABIs should remain logically identical.

## Test/Build Signals
- Only compiled when `ENABLE_DUAL_ABI` is true.
- Old-ABI filesystem operation tests and link checks are the meaningful validation path.
- The explicit `cow-fs_ops.lo/.o: fs_ops.cc` dependency in the makefile is a strong build-maintenance signal for this wrapper.
