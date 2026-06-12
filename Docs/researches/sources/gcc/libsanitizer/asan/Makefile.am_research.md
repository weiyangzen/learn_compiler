# Research: sources/gcc/libsanitizer/asan/Makefile.am

## Purpose
Automake input for building the `libasan` runtime inside GCC’s `libsanitizer` import.

## Important APIs/data structures
- Variables:
  - `AM_CPPFLAGS`
  - `DEFS`
  - `AM_CXXFLAGS`
  - `AM_CCASFLAGS`
  - `ACLOCAL_AMFLAGS`
  - `toolexeclib_LTLIBRARIES`
  - `nodist_toolexeclib_HEADERS`
  - `asan_files`
  - `libasan_la_SOURCES`
  - `libasan_la_LIBADD`
  - `libasan_la_LDFLAGS`
- Custom rule:
  - `libasan_preinit.o: asan_preinit.o`

## Control flow
- Defines preprocessor configuration macros for the ASan runtime, with extra Darwin-specific defines when `USING_MAC_INTERPOSE` is enabled.
- Sets strict C++ compilation flags tailored for sanitizer runtime code: PIC, hidden visibility, no exceptions/RTTI, GNU++17, unwind tables, and raw libstdc++ flags from GCC config.
- Lists the ASan source inventory, including OS-specific sources and one assembly interceptor file.
- Builds `libasan.la`, linking against `sanitizer_common`, `lsan`, optional `interception`, optional `libbacktrace`, and raw libstdc++ linker flags.
- Adds optional Darwin rpath linker adjustments and copies `asan_preinit.o` into installed `libasan_preinit.o`.
- Repeats the top-level `AM_MAKEFLAGS` pass-through pattern for recursive invocations.

## Dependencies
- `sanitizer_common`, `lsan`, optional `interception`, optional `libbacktrace`.
- Configure substitutions such as `link_libasan`, `LIBSTDCXX_RAW_CXX_*`, `ENABLE_DARWIN_AT_RPATH`, `USING_MAC_INTERPOSE`.
- `libtool-version` file for `-version-info`.

## Integration points
- Built as a subdirectory of the top-level `libsanitizer` make.
- Produces the GCC-installed AddressSanitizer runtime library and preinit object.
- Links against sibling sanitizer libraries defined elsewhere in the same imported subtree.

## Risks
- Source inventory spans many platform-specific files; configure condition mismatches can compile unsupported code or omit required objects.
- Toolchain flags are intentionally unusual (`-fno-exceptions`, `-fno-rtti`, hidden visibility); changes here can alter runtime ABI or unwinding behavior.
- The manual copy rule for `libasan_preinit.o` is simple but easy to overlook during install/debug work.

## Test/build signals
- Successful creation of `libasan.la` and `libasan_preinit.o` is the immediate build signal.
- Link correctness depends on sibling sanitizer libraries being built with compatible flags.
- Runtime validation comes from ASan-enabled executables loading the produced runtime correctly on supported targets.
