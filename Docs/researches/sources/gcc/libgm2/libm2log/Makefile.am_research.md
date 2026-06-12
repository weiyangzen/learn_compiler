# Research: sources/gcc/libgm2/libm2log/Makefile.am

## Purpose
This automake file defines the build and installation process for `libm2log`, the legacy/log-oriented GNU Modula-2 runtime library. It assembles a set of Modula-2 modules plus the native `Break.c` helper and installs the library interfaces in the GCC runtime tree.

## Important APIs/data structures
- Conditional library target: `if BUILD_LOGLIB`, `toolexeclib_LTLIBRARIES = libm2log.la`.
- Source inventories: `M2DEFS`, `M2MODS`, `libm2log_la_SOURCES`.
- Dependency on the PIM runtime: `libm2log_la_DEPENDENCIES = ../libm2pim/SYSTEM.def ...`.
- Build flags: `libm2log_la_CFLAGS`, `libm2log_la_M2FLAGS`, `libm2log_la_LINK`.
- Installation target: `M2LIBDIR = /m2/m2log/`.

## Control flow
When `BUILD_LOGLIB` is true, the file builds `libm2log.la` from the listed Modula-2 modules and `Break.c`. Before compiling the Modula-2 sources, it ensures `../libm2pim/SYSTEM.def` exists by recursively invoking make in `../libm2pim`. The `.mod.lo` rule then compiles each module with `GM2_FOR_TARGET`. Installation mirrors sibling libraries by copying `.def` and `.mod` files from either the build tree or source tree into the multilib-aware runtime directory.

## Dependencies
- Configure substitutions from `configure.ac`.
- `libm2pim` for `SYSTEM.def`, reflecting a direct runtime dependency.
- GM2 library source trees for log, PIM, and ISO module search paths.
- Libtool and the target GM2 compiler.

## Integration points
- Ties `libm2log` to `libm2pim` explicitly through the generated `SYSTEM.def` prerequisite and PIM module search path.
- Builds `Break.c`, the only listed native source in this library.
- Installs interfaces under `/m2/m2log/` for compiler/runtime consumption.

## Risks
- Cross-library dependency on `../libm2pim/SYSTEM.def` means build ordering matters.
- Unlike some sibling makefiles, there is no explicit `.c.lo` rule shown, so native-source handling relies more on automake defaults.
- The large module list is manually curated and can drift from the actual library contents.

## Test/build signals
- A correct build emits `libm2log.la`, `.lo` outputs for all listed modules, and a `Break` object.
- The recursive `../libm2pim/SYSTEM.def` target is an important signal that inter-library dependencies are wired correctly.
- Installation should populate `$(inst_libdir)/m2/m2log/` with both definition and module files.
