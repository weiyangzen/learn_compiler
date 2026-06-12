# Research: sources/gcc/libstdc++-v3/src/c++17/cow-fs_path.cc

## Purpose
Wraps the main filesystem path implementation for the legacy copy-on-write string ABI. It allows `std::filesystem::path` and associated out-of-line path logic to be built for old-ABI users in dual-ABI libstdc++ configurations.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`: forces old-ABI string semantics.
- `#include "fs_path.cc"`: reuses the shared path implementation source.

## Control Flow
- There is no standalone runtime behavior here.
- Build-time behavior is to compile `fs_path.cc` a second time with legacy ABI settings, producing a separate ABI-specific object file.
- All path parsing, formatting, and native-path logic remain defined in the included implementation file.

## Dependencies
- Direct dependency on `fs_path.cc`.
- Selected only by dual-ABI build logic in the C++17 makefiles.
- Inherits filesystem/path dependencies from the included source.

## Integration Points
- One third of the old-ABI filesystem wrapper set, alongside directory and operations wrappers.
- Necessary because `std::filesystem::path` is deeply tied to string ABI details, so old-ABI consumers cannot reuse the new-ABI object transparently.

## Risks
- ABI divergence is the central concern; the wrapper must track the shared implementation exactly.
- Because `path` is string-heavy, it is particularly sensitive to accidental ABI/configuration mismatches.
- Build-rule drift could leave legacy path symbols stale relative to the shared `fs_path.cc` logic.

## Test/Build Signals
- Compiled only in `ENABLE_DUAL_ABI` builds.
- Link and behavior parity checks for old-ABI filesystem path operations are the practical validation surface.
- The `cow-fs_path` dependency rule in `Makefile.am` is an explicit signal that this wrapper must rebuild when `fs_path.cc` changes.
