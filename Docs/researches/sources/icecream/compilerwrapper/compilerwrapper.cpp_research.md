# Research: sources/icecream/compilerwrapper/compilerwrapper.cpp

## Purpose
This file implements a compatibility wrapper used inside packaged environments when Clang must coexist with older Icecream remotes that still expect `/usr/bin/gcc` or `/usr/bin/g++`. It decides at runtime whether to invoke Clang or the real GCC/G++ binary and strips Icecream-added options Clang does not understand.

## Important APIs/Data Structures
The only entry point is `main(int argc, char *argv[])`. Internal state consists of booleans such as `iscxx`, `isclang`, and `haveclangarg`, plus a dynamically built `char** args` array whose first element is rewritten from the wrapper path to `clang`, `gcc.bin`, or `g++.bin`.

## Control Flow
The wrapper first infers whether it is acting as a C++ frontend by examining whether `argv[0]` ends in `++`. It then checks for the extra Icecream-injected `"clang"` marker argument, rewrites `args[0]` to the real compiler path beside the wrapper, falls back to Clang if the GCC binary is absent, and either copies arguments verbatim for GCC or, for Clang, injects `-no-canonical-prefixes`, moves `-x c/c++` early, removes `-fpreprocessed`, and strips specific GCC garbage-collection `--param` options before calling `execv()`.

## Dependencies
This file uses only standard C/C++ headers and `execv`, so it is intentionally isolated from the rest of the Icecream codebase. That keeps the packaged environment small and avoids linking against project libraries.

## Integration Points
`icecc-create-env.in` installs this binary as `/usr/bin/gcc` and `/usr/bin/g++` in Clang-based environments, while the real GCC binaries are stored as `gcc.bin` and `g++.bin`. The client’s remote compilation protocol adds the extra `"clang"` argument that lets the wrapper choose the Clang path on compatible jobs.

## Risks
Argument rewriting is tightly coupled to observed Clang/GCC behaviors, so new unsupported GCC-specific flags could still leak through and break remote Clang invocation. The path resolution also assumes the wrapper lives next to the real compiler binaries in the unpacked environment, making packaging layout changes dangerous.

## Test/Build Signals
The file includes an optional `DEBUG` block that prints pre- and post-rewrite arguments, which is the main built-in diagnostic aid. In practice, successful remote Clang builds on older remotes are the integration signal that this wrapper is behaving correctly.
