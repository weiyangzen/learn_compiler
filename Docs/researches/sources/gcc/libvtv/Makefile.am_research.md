# Research: sources/gcc/libvtv/Makefile.am

## Purpose
`Makefile.am` is the hand-maintained Automake input for the `libvtv` runtime library. It defines when `libvtv` is built, which sources and headers belong to the runtime, where the library and headers are installed, and how generated or symlinked helper sources are materialized before compilation.

## Important APIs/Data Structures
- Automake conditionals: `ENABLE_VTABLE_VERIFY`, `VTV_CYGMIN`, and `VTV_NO_OBSTACK` gate whether the library, the testsuite subdirectory, Windows-specific stubs, and `obstack.c` are present in the build.
- Library variables: `toolexeclib_LTLIBRARIES`, `libvtv_la_SOURCES`, `libvtv_stubs_la_SOURCES`, `libvtv_la_LIBADD`, and the corresponding `*_LDFLAGS` define the link products and platform-specific link additions.
- Source/header sets: `vtv_headers`, `vtv_sources`, and `vtv_stubs_sources` are the core file lists Automake expands into install and compile rules.
- Installation paths: `libvtv_includedir` installs headers under GCC's target/versioned include tree instead of a generic prefix include directory.
- Toolchain overrides: `CXXVTV=$(CC_FOR_TARGET)` and `CXXLD=$(CC_FOR_TARGET)` deliberately force C++-tagged compilation and linking through the target C compiler driver.

## Control Flow
The file first decides whether recursive descent includes `testsuite` based on `ENABLE_VTABLE_VERIFY`. It then computes `gcc_version` from `gcc/BASE-VER`, sets preprocessor and compiler flags, and declares the `libvtv` outputs guarded by the same feature conditional. Build-time source generation is handled through explicit targets for `vtv_start.c`, `vtv_end.c`, optional `obstack.c`, and optional `vtv_stubs.cc`, each created as symlinks into sibling GCC directories. After the source lists are assembled, the file overrides the default C++ compile/link commands so libtool still uses `--tag=CXX` but invokes the target C driver, then includes `../multilib.am` so the library participates in GCC multilib expansion.

## Dependencies
- GCC top-level config substitutions such as `@get_gcc_base_ver@`, `@DEFS@`, `@LIBSTDCXX_RAW_CXX_CXXFLAGS@`, and `$(CC_FOR_TARGET)` must be provided by `configure`.
- Source symlink targets come from adjacent trees: `libgcc/vtv_start.c`, `libgcc/vtv_end.c`, `libiberty/obstack.c`, and `libstdc++-v3/libsupc++/vtv_stubs.cc`.
- Link behavior depends on libtool and Automake variables such as `$(lt_host_flags)`, `$(LIBTOOL)`, and `$(LN_S)`.
- Header installation depends on GCC’s versioned runtime layout under `$(libdir)/gcc/$(target_alias)/$(gcc_version)/include`.

## Integration Points
- Feeds directly into Automake to generate `Makefile.in`, so every variable and conditional here becomes part of the configured build rules.
- Couples `libvtv` to GCC’s multilib framework through `include $(top_srcdir)/../multilib.am`.
- Shares runtime boundary objects with `libgcc` via `vtv_start.c` and `vtv_end.c`, ensuring the map-symbol boundaries used by VTV are linked consistently.
- Pulls in libstdc++ raw C++ flags and, on Cygwin/MinGW-style targets, exposes a separate `libvtv_stubs.la` for Windows-specific support code.

## Risks
- The build relies on symlink creation for generated sources; environments with restricted symlink support can fail before compilation starts.
- `AM_CXXFLAGS += -Wl,-u_vtable_map_vars_start,-u_vtable_map_vars_end` assumes the linker accepts forced undefined-symbol retention in that form; unsupported toolchains may fail or silently drop the intended anchors.
- Using `CC_FOR_TARGET` as the effective C++ compiler is intentional for dependency minimization, but it risks breakage if the target C driver stops accepting the C++-tagged flags or required runtime semantics.
- The `VTV_NO_OBSTACK` rule creates an empty `config.h` locally before compiling imported `obstack.c`; that workaround is fragile if `obstack.c` later expects configured feature macros.
- Feature-guarded empty source/header variables in the disabled case mean downstream scripts must tolerate a configured `libvtv` directory that installs nothing.

## Test/Build Signals
- `SUBDIRS = testsuite` only appears when `ENABLE_VTABLE_VERIFY` is enabled, so tests are a positive signal that the runtime was configured on.
- `BUILT_SOURCES = vtv_start.c vtv_end.c` shows the normal `all` path requires pre-build materialization even before libtool compilation.
- The presence of `libvtv.la` in `toolexeclib_LTLIBRARIES` indicates the intended artifact is a target-execution runtime library, not just a host utility.
- Inclusion of `multilib.am` signals that successful builds are expected across multiple target library variants, not only the default configuration.
