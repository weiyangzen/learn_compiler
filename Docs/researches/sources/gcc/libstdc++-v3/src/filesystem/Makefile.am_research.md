# Research: sources/gcc/libstdc++-v3/src/filesystem/Makefile.am

## Purpose
This Automake source defines how the separate filesystem TS/static library `libstdc++fs.la` and the convenience archive `libstdc++fsconvenience.la` are built.

## Important APIs/Data Structures
- `toolexeclib_LTLIBRARIES = libstdc++fs.la`
- `noinst_LTLIBRARIES = libstdc++fsconvenience.la`
- `sources = dir.cc ops.cc path.cc ${cxx11_abi_sources}`
- Conditional `cxx11_abi_sources = cow-dir.cc cow-ops.cc cow-path.cc` under `ENABLE_DUAL_ABI`
- `AM_CXXFLAGS` using `-std=gnu++17`
- `LTCXXCOMPILE`, `CXXLINK`, `CLEANFILES`

## Control Flow
Build flow is declarative:
1. Always compile the main filesystem sources `dir.cc`, `ops.cc`, and `path.cc`.
2. Add ABI-wrapper sources only when dual ABI is enabled.
3. Build both an installable archive and a convenience archive from the same source list.
4. Use libtool helper commands for compile/link/install behavior.

## Dependencies
- `fragment.am`
- Main filesystem implementation sources and optional dual-ABI wrappers

## Integration Points
- The convenience library is later consumed by the experimental library build.
- The conditional wrapper sources are how old-ABI filesystem symbols are added without duplicating main implementation files.

## Risks
- Build composition changes under `ENABLE_DUAL_ABI`; missing wrapper sources would leave old-ABI symbol gaps.
- Directory flags must stay on C++17 because filesystem support depends on that language level.

## Test/Build Signals
- Useful build checks are with and without `ENABLE_DUAL_ABI`, and verification that both `libstdc++fs.la` and `libstdc++fsconvenience.la` are produced from the expected source set.
