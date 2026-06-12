# Research: sources/gcc/libsanitizer/hwasan/Makefile.in

## Purpose
`Makefile.in` is the generated Automake output consumed by `config.status` to produce the final `hwasan/Makefile`. It expands the build contract from `Makefile.am` into concrete targets, dependency rules, installation logic, and libtool invocation scaffolding.

## Important APIs/Data Structures
Important variables mirror the Automake source: `AM_CPPFLAGS`, `AM_CXXFLAGS`, `hwasan_files`, `libhwasan_la_SOURCES`, `libhwasan_la_LIBADD`, `libhwasan_la_LDFLAGS`, and `AM_MAKEFLAGS`. The generated target graph includes `all-am`, `install-toolexeclibLTLIBRARIES`, `install-nodist_toolexeclibHEADERS`, clean/distclean rules, and the explicit `libhwasan_preinit.o` copy recipe.

## Control Flow
At configure time, `config.status` substitutes placeholders such as `@link_libhwasan@`, `@top_builddir@`, and `@toolexeclibdir@`. At build time, the makefile compiles every source in `hwasan_files`, links `libhwasan.la` via libtool, and installs both the library and `libhwasan_preinit.o`. Regeneration paths also exist for maintainers: `$(srcdir)/Makefile.in` depends on Automake refresh rules and top-level `config.status`.

## Dependencies
It depends on Automake/libtool conventions, `configure` substitutions, and generated top-level files like `config.status`. It also encodes optional append fragments for conditional libs (`am__append_1`, `am__append_2`) originating from configure-time feature tests.

## Integration Points
This file is the concrete handoff between `configure.ac` and the HWASan runtime compilation units. The source list ties directly to the runtime implementation files, while the install targets feed GCC’s runtime library layout under `toolexeclibdir`.

## Risks
Because it is generated, manual edits are fragile and will be overwritten. Divergence between `Makefile.am` and a checked-in `Makefile.in` can create confusing build-only regressions. Its long install/clean logic also makes packaging bugs harder to audit than the shorter Automake source.

## Test/Build Signals
Useful signals include the substituted `link_libhwasan` value, the presence of `libhwasan_preinit.o` install rules, and the complete `hwasan_files` list. If Automake regeneration is correct, those should match `Makefile.am` and produce a linkable `libhwasan.la`.
