# Research: sources/gcc/libstdc++-v3/libsupc++/Makefile.am

## Purpose
This Automake source file defines how `libsupc++` and its convenience variant are built, linked, and installed inside libstdc++.

## Important APIs/data structures
- Library targets:
  - `toolexeclib_LTLIBRARIES = libsupc++.la`
  - `noinst_LTLIBRARIES = libsupc++convenience.la`
- Header installation sets:
  - `std_HEADERS`
  - `bits_HEADERS`
- Source lists:
  - optional hosted `c_sources = cp-demangle.c`
  - `sources = ...` large list of runtime support `.cc` files including the listed `array_type_info.cc` and `atexit_arm.cc`
  - optional `vtv_sources`
- Custom compile/link variables: `AM_CXXFLAGS`, `C_INCLUDES`, `C_COMPILE`, `LTCOMPILE`, `LTCXXCOMPILE`, `CXXLINK`, `LTLDFLAGS`.
- Custom rules for generated or symlinked sources: `cp-demangle.c`, `atomicity.cc`.

## Control flow
- Automake conditionals include hosted-only C sources and optional VTV stubs.
- Both `libsupc++.la` and `libsupc++convenience.la` are built from the same effective source set.
- `cp-demangle.c` is symlinked from libiberty and compiled with the C compiler plus `-Wno-error`.
- `atomicity.cc` is symlinked from a configured source path and compiled with `-fwrapv`.
- Darwin-specific rules override compilation flags for `new_opvnt`.
- Custom install and uninstall targets place standard headers in `$(gxx_include_dir)` and bits headers in `$(gxx_include_dir)/bits`.

## Dependencies
- Includes `$(top_srcdir)/fragment.am`.
- Depends on Automake/Libtool variables supplied by the surrounding GCC build.
- Pulls sources from libstdc++, libiberty, and configured atomicity paths.

## Integration points
- This file is the authoritative source from which `Makefile.in` is generated.
- It ties `libsupc++` both into standalone installation and into the static `libstdc++.a` via the convenience library.
- Header installation here shapes the public and internal include surface for exception and ABI support headers.

## Risks
- The build relies on symlinked/generated sources and configured paths, which can fail in unusual build environments.
- Divergence between standalone and convenience-library expectations would affect both installed runtime support and static libstdc++ composition.
- Compiler/link flag ordering is intentionally custom and fragile enough to be documented in comments.

## Test/build signals
- The extensive comments about libtool tags, flag ordering, and link-driver choice are strong signals that build portability has historically been delicate.
- Successful `automake` regeneration and library builds are the primary validation for this file.
