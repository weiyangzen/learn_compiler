# Research: sources/gcc/libsanitizer/sanitizer_common/Makefile.am

## Purpose
This is the authoritative automake source for building `libsanitizer_common.la`. It defines compiler flags, optional `libbacktrace` integration, the source-file manifest, and the make-variable forwarding needed when libsanitizer is built from GCC’s top-level build system.

## Important APIs/data structures
- `AM_CPPFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS` define include paths and compilation behavior.
- `sanitizer_common_files` lists the compilation units that make up the library.
- `libsanitizer_common_la_SOURCES`, `_LIBADD`, and `_DEPENDENCIES` define the libtool target.
- `AM_MAKEFLAGS` forwards a large set of top-level variables into recursive makes.

## Control flow
Automake interprets these variables rather than calling functions directly. Conditional blocks such as `if LIBBACKTRACE_SUPPORTED` extend flags, and `sanitizer_platform_limits_freebsd.lo: AM_CXXFLAGS += -DUSE_SYSTEM_MD5` applies a per-object override.

## Dependencies
The file depends on configure substitutions like `@get_gcc_base_ver@`, `@RPC_DEFS@`, `$(LIBSTDCXX_RAW_CXX_CXXFLAGS)`, and optional libbacktrace include paths. It also assumes the top-level GCC/libsanitizer build layout.

## Integration points
This manifest is where `sancov_flags.cpp`, `sanitizer_allocator.cpp`, and `sanitizer_allocator_checks.cpp` become part of `libsanitizer_common.la`. Keeping it aligned with the vendored source tree is critical after running `merge.sh`.

## Risks
The forwarded make-variable list is long and brittle; missing or duplicated entries can produce hard-to-debug top-level build issues. The source list must be updated manually or regenerated when upstream changes, and stale `Makefile.in` output becomes likely if this file changes without rerunning automake.

## Test/build signals
The strongest signal is the explicit source manifest and `-std=gnu++17` / `-fvisibility=hidden` build configuration. Optional `SANITIZER_LIBBACKTRACE` defines also show that some runtime behavior depends on configure-time feature detection, not just source availability.
