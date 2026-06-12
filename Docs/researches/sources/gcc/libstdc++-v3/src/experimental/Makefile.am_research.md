# Research: sources/gcc/libstdc++-v3/src/experimental/Makefile.am

## Purpose
This Automake source defines how `libstdc++exp.la` is built for experimental library additions, currently centered on `contract26.cc` plus optional convenience libraries from other subtrees.

## Important APIs/Data Structures
- `toolexeclib_LTLIBRARIES = libstdc++exp.la`
- Conditional `filesystem_lib` and `backtrace_lib`
- `sources = contract26.cc`
- Special compile rules for `contract26.lo` and `contract26.o` using `-std=gnu++26 -fcontracts`
- `libstdc__exp_la_LIBADD` / `DEPENDENCIES`
- `AM_CXXFLAGS`, `LTCXXCOMPILE`, `CXXLINK`

## Control Flow
Build flow is declarative:
1. Select optional dependency archives based on `ENABLE_FILESYSTEM_TS` and `ENABLE_BACKTRACE`.
2. Compile `contract26.cc` with explicit C++26 contracts flags, overriding the directory-wide default `-std=gnu++20`.
3. Link `libstdc++exp.la` against the C++23/C++26 convenience libraries and optional filesystem/backtrace convenience archives.

## Dependencies
- `fragment.am`
- `src/c++23/libc++23convenience.la`
- `src/c++26/libc++26convenience.la`
- Optional `src/filesystem/libstdc++fsconvenience.la`
- Optional `src/libbacktrace/libstdc++_libbacktrace.la`

## Integration Points
- Couples the experimental library to filesystem TS and backtrace support when configured.
- Encodes the one-file source list and the language-standard override needed for contracts.

## Risks
- Directory-wide `AM_CXXFLAGS` use `-std=gnu++20`, so the explicit per-file compile rules are essential; removing them would silently miscompile `contract26.cc`.
- Optional dependency toggles change link composition significantly.

## Test/Build Signals
- The presence of dedicated `contract26.lo`/`.o` rules is the key build signal.
- Successful linking of `libstdc++exp.la` with and without optional features is the main verification target.
