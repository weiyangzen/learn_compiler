# Research: sources/gcc/libstdc++-v3/src/c++20/Makefile.am

## Purpose
Defines the Automake source list and compile rules for libstdc++'s C++20 runtime convenience library.

## Important APIs/Data Structures
- `noinst_LTLIBRARIES = libc++20convenience.la`
- `sources = tzdb.cc format.cc atomic.cc clock.cc syncbuf.cc`
- `inst_sources` gated by `ENABLE_EXTERN_TEMPLATE`
- `extra_string_inst_sources = cow-string-inst.cc` gated by `ENABLE_DUAL_ABI`
- Custom compile rules for `format.cc` and `format-inst.cc`
- Tool variables: `AM_CXXFLAGS`, `LTCXXCOMPILE`, `CXXLINK`

## Control Flow
Automake conditionals determine whether extern-template instantiation units and dual-ABI string instantiations are built. `GLIBCXX_HOSTED` decides whether the convenience library receives sources at all. `format.cc` is compiled specially with `-std=gnu++26 -fno-access-control`, and `format-inst.cc` gets `-fexec-charset=UTF-8`.

## Dependencies
- Includes `$(top_srcdir)/fragment.am`.
- Relies on configure-time variables such as `ENABLE_DUAL_ABI`, `ENABLE_EXTERN_TEMPLATE`, and `GLIBCXX_HOSTED`.

## Integration Points
This file is the authoritative build description for the listed C++20 source files. `Makefile.in` is generated from it and should reflect the same source membership and special rules.

## Risks
- The special `format.cc` rule means ordinary `AM_CXXFLAGS` changes are not enough to reason about that unit’s language mode or access-control behavior.
- Dual-ABI and extern-template conditionals can silently change which symbols are emitted across configurations.

## Test/Build Signals
- Hosted-only build gate: `libc__20convenience_la_SOURCES` is empty for non-hosted builds.
- Explicit dependency `cow-string-inst.lo ... : string-inst.cc` shows the COW variant is a derived build of the same implementation.
