# Research: sources/gcc/libsanitizer/lsan/Makefile.am

## Purpose
This Automake source file defines how standalone LeakSanitizer is built. It produces both an internal convenience library with common pieces and, when supported, the installable `liblsan` runtime.

## Important APIs/data structures
- `libsanitizer_lsan.la` is the internal library built from `lsan_common*` sources.
- `liblsan.la` is the runtime library built from the full `lsan_files` list, including `lsan.cpp`, allocator, interceptors, thread support, and platform files.
- `LSAN_SUPPORTED` gates installation of `liblsan.la` and `liblsan_preinit.o`.
- `liblsan_la_LIBADD` pulls in `sanitizer_common`, `interception`, and optionally `libsanitizer_libbacktrace`.
- Compilation flags mirror other sanitizer runtimes: PIC, hidden visibility, no exceptions/RTTI, and GNU++17.

## Control flow
Build flow starts by compiling common sources into `libsanitizer_lsan.la`. When the platform supports LSan, the larger runtime is linked from the full source set and its dependencies, with Darwin-specific rpath adjustments if enabled.

## Dependencies
Dependencies include sanitizer common, the interception library, optional libbacktrace support, libtool version metadata, and top-level GCC/libsanitizer build variables.

## Integration points
This file is the build-level integration hub for the LSan subset. It connects the runtime core in `lsan.cpp`, the allocator in `lsan_allocator.cpp`, interception support from `libinterception.la`, and optional symbolization support from libbacktrace.

## Risks
The file coordinates several optional and platform-dependent pieces, so support-gating errors can cause partial builds or missing runtime functionality. The split between internal and installed libraries also means source additions must land in the correct target list.

## Test/build signals
The optional linkage to `libsanitizer_libbacktrace.la` is an explicit feature signal. The copied `liblsan_preinit.o` artifact also shows that startup-order behavior matters for the runtime.
