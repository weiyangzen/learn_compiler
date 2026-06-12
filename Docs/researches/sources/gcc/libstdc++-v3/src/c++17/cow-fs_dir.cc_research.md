# Research: sources/gcc/libstdc++-v3/src/c++17/cow-fs_dir.cc

## Purpose
Provides a dual-ABI wrapper that rebuilds the shared filesystem directory implementation with the legacy copy-on-write string ABI. It exists so `std::filesystem::directory_entry` and related directory machinery remain available to old-ABI consumers when dual ABI is enabled.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`: forces the legacy string ABI for this translation unit.
- `#include "fs_dir.cc"`: textually reuses the main directory implementation source instead of maintaining a separate copy.

## Control Flow
- No independent runtime logic lives here.
- Compile-time flow is simple: force old ABI, include `fs_dir.cc`, and emit the directory-related symbols a second time under the legacy ABI namespace/mangling.
- Rebuild dependencies are declared in `src/c++17/Makefile.am` so this wrapper tracks changes to `fs_dir.cc`.

## Dependencies
- Depends entirely on the implementation inside `fs_dir.cc`.
- Included only in dual-ABI builds selected by the C++17 makefile.
- Inherits whatever filesystem, OS, and libstdc++ internal dependencies `fs_dir.cc` itself uses.

## Integration Points
- Part of libstdc++'s dual-ABI filesystem support, complementing `cow-fs_ops.cc` and `cow-fs_path.cc`.
- Ensures old-ABI code can link against the same directory implementation logic as new-ABI code, just under different ABI settings.

## Risks
- Wrapper correctness depends on `fs_dir.cc` being safe to include under different ABI macro states.
- Any accidental direct edits here instead of in `fs_dir.cc` would create behavior skew between ABIs.
- If dual-ABI build rules stop rebuilding this object when `fs_dir.cc` changes, stale symbols become possible.

## Test/Build Signals
- Present only when `ENABLE_DUAL_ABI` is active in the C++17 makefiles.
- Validation is mainly through successful old-ABI filesystem linkage and parity with the new-ABI implementation.
- Build dependency rules in `Makefile.am` explicitly tie `cow-fs_dir.o/.lo` to `fs_dir.cc`, which is an important maintenance signal.
