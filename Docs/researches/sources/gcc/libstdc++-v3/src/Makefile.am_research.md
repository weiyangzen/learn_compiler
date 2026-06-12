# Research: sources/gcc/libstdc++-v3/src/Makefile.am

## Purpose
Defines the top-level libstdc++ `src` build: which subdirectories participate, how compatibility objects are compiled, how convenience libraries are linked into `libstdc++.la`, and how symbol-versioning artifacts are generated.

## Important APIs/data structures
- Source group variables: `cxx98_sources`, `cxx11_sources`, `cxx0x_compat_sources`, `ldbl_compat_sources`, `ldbl_alt128_compat_sources`.
- Primary targets: `libstdc++.la`, optional `libvtv.la`, and `libstdc++convenience.la`.
- Key build variables: `libstdc___la_SOURCES`, `libstdc___la_LIBADD`, `libstdc___la_LDFLAGS`, `LTCXXCOMPILE`, `CXXLINK`, `version_arg`, and `version_dep`.
- Maintenance targets: `libstdc++-symbols.ver`, Darwin/Sun export derivatives, and debug-build stamps.

## Control flow
- Chooses hosted-only subdirectories and optional filesystem/backtrace/experimental components.
- Builds compatibility source lists conditionally from ABI and long-double configuration flags.
- Links `libstdc++.la` from convenience libraries produced by `libsupc++`, `src/c++98`, `src/c++11`, `src/c++17`, `src/c++20`, and `src/c++23`.
- Applies custom compile rules for long-double compatibility objects and the C++11 compatibility translation units so they get the required ABI flags or `-std=gnu++11`.
- Generates platform-specific symbol export inputs when symbol versioning is enabled, invoking `scripts/make_exports.pl` for Darwin.
- Provides a parallel debug-tree build path by rewriting subordinate makefiles under `debug/`.

## Dependencies
- Automake/libtool infrastructure via `fragment.am`.
- Subdirectory convenience libraries and symbol version files from the broader libstdc++ build.
- Shell helpers such as `libtool-ldflags`, `make_sunver.pl`, and `scripts/make_exports.pl`.

## Integration points
- This file is the build integration point for every listed compatibility source in `src/` and for the `src/c++11` convenience library.
- `make_exports.pl` is wired here under `ENABLE_SYMVERS_DARWIN`.
- The debug-build machinery mirrors the whole `src` subtree under `debug/`.

## Risks
- ABI-sensitive flag plumbing is dense; changing conditional source lists or compile rules can silently drop required compatibility symbols.
- The distinction between shared-only compatibility behavior (`-D_GLIBCXX_SHARED`) and static builds is subtle and easy to regress.
- Symbol-version generation spans multiple platform branches, so mistakes can be target-specific and hard to spot locally.

## Test/build signals
- Strong build signals are explicit: custom object rules for compatibility files, link composition for `libstdc++.la`, and export-list generation.
- Successful hosted builds across GNU, Darwin, and Sun symbol-versioning modes are the clearest validation that this file's logic is correct.
