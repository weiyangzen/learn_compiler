# Research: sources/gcc/libphobos/libdruntime/Makefile.am

## Purpose
This Automake source defines how `libgdruntime` is compiled, linked, installed, and merged into `libgphobos`. It is the authoritative handwritten build description for druntime before Automake expands it into `Makefile.in`.

## Important APIs/data structures
- Core variables: `D_EXTRA_DFLAGS`, `AM_DFLAGS`, `AM_CFLAGS`, `AM_CCASFLAGS`.
- Source-set aggregators: `DRUNTIME_SOURCES_CONFIGURED`, `ALL_DRUNTIME_SOURCES`, `ALL_DRUNTIME_INSTALL_DSOURCES`.
- Library targets: `libgdruntime.la` and `libgdruntime_convenience.la`.
- Conditional inputs: `DRUNTIME_OS_*`, `DRUNTIME_CPU_*`, `ENABLE_DARWIN_AT_RPATH`, `DRUNTIME_OS_MINFO_BRACKETING`.

## Control flow
- Starts from common D source lists, then conditionally appends OS-specific and CPU-specific sources selected by `configure`.
- Builds fallback `gcc/drtbegin.o` and `gcc/drtend.o` when the linker cannot synthesize minfo section boundaries.
- Produces one installable runtime library and one convenience library with matching source sets so Phobos can statically absorb druntime objects.
- Installs D/DI sources into `$(gdc_include_dir)` with a custom `install-data-local` loop that handles generated and source-tree files.

## Dependencies
- Includes `$(top_srcdir)/d_rules.am`.
- Consumes many substitutions from `configure.ac` and `m4/druntime/*.m4`, including link flags, warning flags, CET flags, and library dependencies.
- Depends on generated files `gcc/config.d` and `gcc/libbacktrace.d`.

## Integration points
- Pulls in architecture helpers like `config/*/switchcontext.S` and TLS helpers for IBM Z.
- Exports `libgdruntime_convenience.la` to [src/Makefile.am](/home/sansha-2/Github/learn_compiler/sources/gcc/libphobos/src/Makefile.am) for inclusion in `libgphobos`.
- Installs headers/modules used by external GDC builds via the configured include directory.

## Risks
- The source lists are generated elsewhere but committed here; drift between generator output and manual conditionals can break target coverage.
- The custom install loop bypasses some Automake abstractions, so path or generated-file mistakes are not caught early.
- Shared-library flags mix libtool PIC behavior with D version defines; target-specific regressions can be subtle.

## Test/build signals
- Presence of dual targets (`libgdruntime.la`, convenience variant) indicates both standalone and integrated build paths are expected.
- Conditional inclusion of assembly context-switch files is a direct build signal for fiber support on each CPU.
- Explicit `LIBATOMIC` and `LIBBACKTRACE` wiring shows feature detection results are expected from configure time.
