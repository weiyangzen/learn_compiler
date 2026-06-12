# Research: sources/gcc/libstdc++-v3/src/c++26/Makefile.am

## Purpose
This Automake source file defines the build for libstdc++’s C++26 runtime additions. It is a smaller analogue of the other standard-version subdirectory makefiles and currently covers `debugging.cc` and `text_encoding.cc`.

## Important APIs/Data Structures
- `noinst_LTLIBRARIES = libc++26convenience.la` declares the convenience archive for these runtime objects.
- `sources` lists `debugging.cc` and `text_encoding.cc`.
- `libc__26convenience_la_SOURCES` is gated by `GLIBCXX_HOSTED`.
- `AM_CXXFLAGS`, `LTCXXCOMPILE`, `CXXLINK`, and `LTLDFLAGS` define the effective compile and link configuration for this subtree.

## Control Flow
- The file’s logic is mostly declarative: it selects hosted-only sources, applies `-std=gnu++26`, and inherits the standard libtool wrapper commands used by libstdc++.
- Extern-template support is wired in structurally but currently leaves `inst_sources` empty.

## Dependencies
- Includes the shared `fragment.am`.
- Consumes global configure substitutions such as `glibcxx_lt_pic_flag`, `WARN_CXXFLAGS`, `OPTIMIZE_CXXFLAGS`, and `CONFIG_CXXFLAGS`.

## Integration Points
- Produces the C++26 convenience archive linked into the wider libstdc++ build.
- Directly governs the compilation of [debugging.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++26/debugging.cc) and [text_encoding.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++26/text_encoding.cc).

## Risks
- The file is simple, but any mismatch between the listed sources and feature macros in those source files can yield apparently successful yet effectively empty feature support.
- As with other Automake sources, edits require regeneration of `Makefile.in` to affect real builds.

## Test/Build Signals
- This subtree is compiled with `-std=gnu++26`.
- `GLIBCXX_HOSTED` gating signals that these C++26 runtime features are not meant for freestanding configurations.
