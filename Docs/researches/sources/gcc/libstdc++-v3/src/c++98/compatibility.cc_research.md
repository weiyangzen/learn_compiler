# Research: sources/gcc/libstdc++-v3/src/c++98/compatibility.cc

## Purpose
This file emits compatibility symbols for older libstdc++ releases, primarily around classic string and iostream behaviors. It preserves legacy ABI contracts by compiling old-ABI implementations and explicit instantiations under versioned/specially renamed symbol names.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0` forces the old ABI for this translation unit.
- The preprocessor renames types and members such as `istreambuf_iterator`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, and several `basic_string` internals when GNU symbol versioning support is available.
- Explicit specializations of `basic_istream<char>::ignore(streamsize)` and `basic_istream<wchar_t>::ignore(streamsize)` reproduce older behavior, including handling of “large ignore” counts with `numeric_traits<streamsize>`.
- The lower half of the file emits additional explicit instantiations/versioned symbols for older GCC releases, including iterator increment and string-internal helpers.

## Control Flow
- Each `ignore(streamsize)` specialization constructs a sentry, reads directly from the stream buffer, advances in chunks when possible, tracks `_M_gcount`, and sets EOF/bad state bits according to the legacy logic.
- Exception handling preserves `__forced_unwind` semantics and downgrades other failures to `badbit`.
- The file’s symbol-versioning section compiles explicit template instantiations only when the build has the necessary GNU assembler/runtime support.

## Dependencies
- Includes `<bits/c++config.h>`, `<string>`, `<istream>`, `<fstream>`, `<sstream>`, `<cmath>`, and `<ext/numeric_traits.h>`.
- Strongly depends on symbol-versioning feature macros such as `_GLIBCXX_SYMVER_GNU`, `_GLIBCXX_SHARED`, `_GLIBCXX_HAVE_AS_SYMVER_DIRECTIVE`, and `_GLIBCXX_HAVE_SYMVER_SYMBOL_RENAMING_RUNTIME_SUPPORT`.

## Integration Points
- This is a key part of libstdc++’s backward-compatibility story for old binaries expecting pre-C++11 ABI details and older iostream/string symbol names.
- It interoperates with the linker’s symbol versioning machinery rather than with modern header-only semantics alone.

## Risks
- This file is inherently ABI-sensitive: even innocuous implementation cleanup can remove or rename legacy symbols.
- The manual reproduction of old `ignore` behavior is complex and tightly coupled to internal streambuf assumptions.
- Because some logic is enabled only under specific symbol-versioning support, portability failures may only appear on certain toolchain configurations.

## Test/Build Signals
- The long comment blocks enumerating legacy symbol names are strong evidence that symbol-level regression tests matter here.
- Old-ABI mode and conditional symbol renaming are the two most important build signals for this file.
