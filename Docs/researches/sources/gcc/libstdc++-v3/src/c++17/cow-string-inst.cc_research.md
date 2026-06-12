# Research: sources/gcc/libstdc++-v3/src/c++17/cow-string-inst.cc

## Purpose
Explicit-instantiation unit for C++17 string library templates under the legacy copy-on-write ABI. It exists only in dual-ABI builds so old-ABI code still gets the out-of-line string template symbols expected by the C++17 library surface.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`: forces the legacy ABI before including the shared string instantiation source.
- `#include "string-inst.cc"`: emits the actual string template instantiations.
- `#if ! _GLIBCXX_USE_DUAL_ABI #error ...`: compile-time guard preventing this wrapper from being built in non-dual-ABI configurations.

## Control Flow
- No runtime control flow exists locally.
- Compile-time flow:
  - set the legacy ABI,
  - include `string-inst.cc`,
  - fail compilation if the build configuration does not actually support dual ABI.
- This makes the source a safety check as well as an instantiation wrapper.

## Dependencies
- Depends on `string-inst.cc` for emitted symbols.
- Depends on `_GLIBCXX_USE_DUAL_ABI` being enabled.
- Included conditionally from `src/c++17/Makefile.am` when both dual ABI and extern-template support are active.

## Integration Points
- Bridges C++17 string template emission into the old ABI, complementing the old-ABI filesystem wrappers that also depend on legacy string semantics.
- The explicit `#error` makes it a configuration correctness checkpoint inside the build.

## Risks
- The wrapper is intentionally configuration-sensitive; if build-system conditionals and preprocessor state disagree, the file hard-fails compilation.
- Because it emits legacy string symbols, any ABI macro drift can create subtle link incompatibilities across the library.

## Test/Build Signals
- Built only in dual-ABI configurations and generally alongside extern-template support.
- Successful compilation is itself a signal that build-system feature gates are internally consistent.
- Old-ABI string and filesystem linkage in C++17 mode indirectly depends on this unit when explicit template emission is enabled.
