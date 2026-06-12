# Research: sources/gcc/libstdc++-v3/src/c++98/Makefile.am

## Purpose
This Automake source file defines the largest legacy runtime subtree in libstdc++: the C++98/C++03 convenience library. It assembles the core classic library sources, host-specific locale backends, dual-ABI compatibility objects, explicit template instantiations, and several special-case compile rules.

## Important APIs/Data Structures
- `noinst_LTLIBRARIES = libc++98convenience.la` declares the convenience archive for this subtree.
- `host_sources` and `host_sources_extra` describe locale backend files materialized by symlinking configure-selected source files into this directory.
- `sources` enumerates the core runtime sources, including allocators, locale, iostream, containers, exceptions, and TR1 hash support.
- `cxx11_abi_sources`, `cow_string_host_sources`, and `GLIBCXX_ABI_FLAGS` express the dual-ABI compatibility layer.
- Custom compile rules exist for `c++locale.cc`, `strstream.cc`, `concept-inst.cc`, and `parallel_settings.cc`.

## Control Flow
- Configure-selected locale backend implementation files are linked into the build tree with `$(LN_S)` rules before compilation.
- Hosted builds compile the large `sources` list into `libc++98convenience.la`; freestanding builds skip it.
- Dual-ABI compatibility objects are rebuilt with a non-default `_GLIBCXX_USE_CXX11_ABI` value when enabled.
- Deprecated `strstream.cc` is compiled with the backward include directory and deprecation warnings suppressed.
- `concept-inst.cc` and `parallel_settings.cc` receive custom flags to force concept-checking and parallel-mode instantiations.

## Dependencies
- Includes the shared `fragment.am`.
- Consumes many configure substitutions such as `CCODECVT_CC`, `CCOLLATE_CC`, `CLOCALE_CC`, `CMESSAGES_CC`, `CMONEY_CC`, `CNUMERIC_CC`, and `CTIME_CC`.
- Relies on the broader libstdc++ build tree for include directories, ABI flags, and host-specific source selections.

## Integration Points
- This file governs the build of classic runtime pieces like [allocator-inst.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++98/allocator-inst.cc), [bitmap_allocator.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++98/bitmap_allocator.cc), [codecvt.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++98/codecvt.cc), and the compatibility sources.
- It is also the glue point between configure-selected locale implementations and the generic libstdc++ runtime library.

## Risks
- The directory has many feature toggles, ABI variants, and host-specific symlinked sources, so regeneration or packaging mistakes can be difficult to diagnose.
- Special per-file flags mean “uniform compile settings” assumptions do not hold in this subtree.
- Dual-ABI and deprecated-header paths are particularly sensitive to accidental cleanup or refactoring.

## Test/Build Signals
- The file still uses `-std=gnu++98`, which is a strong build contract for these sources.
- Comments document intentional exceptions for deprecated headers, concept checks, and parallel mode, which are good indicators of required regression coverage.
