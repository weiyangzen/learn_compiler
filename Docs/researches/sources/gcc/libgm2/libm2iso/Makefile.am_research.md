# Research: sources/gcc/libgm2/libm2iso/Makefile.am

## Purpose
This automake file defines the build for the main ISO Modula-2 runtime library `libm2iso`. It assembles a large body of `.mod` modules, plus several native wrappers for errno, threads/coroutines, clocks, time, and sockets, then installs both runtime artifacts and Modula-2 interface files.

## Important APIs/data structures
- Conditional library target: `if BUILD_ISOLIB`, `toolexeclib_LTLIBRARIES = libm2iso.la`.
- Large source inventories: `M2DEFS`, `M2MODS`, `libm2iso_la_SOURCES`.
- Mixed-language rules: `.mod.lo`, `.cc.lo`, `.c.lo`.
- Build flags: `libm2iso_la_CFLAGS`, `libm2iso_la_M2FLAGS`, `libm2iso_la_LINK`.
- Generated support assets: `SYSTEM.def`, `M2HEADER_FILES = m2rts.h`.

## Control flow
When `BUILD_ISOLIB` is enabled, the makefile compiles the listed Modula-2 modules with `GM2_FOR_TARGET`, compiles C++ wrappers such as `ErrnoCategory.cc`, `RTco.cc`, `wrapclock.cc`, `wraptime.cc`, and compiles `wrapsock.c` as C. `SYSTEM.def` is generated from the ISO `SYSTEM` sources before Modula-2 compilation. Link flags add `-lm` and optionally Darwin-specific dynamic lookup and rpath behavior. Installation copies `.def` and `.mod` files into `/m2/m2iso/` under the multilib-aware runtime directory.

## Dependencies
- Configure substitutions from `configure.ac`.
- GCC headers and libiberty/include paths named in `C_INCLUDES` and `libm2iso_la_CFLAGS`.
- GM2 ISO and PIM library source trees.
- `makeSystem` helper script.

## Integration points
- Central build hub for several listed wrapper files: `ErrnoCategory.cc`, `RTco.cc`, `m2rts.h`, `wrapclock.cc`, `wrapsock.c`, and `wraptime.cc`.
- Exposes `m2rts.h` as a local header for native wrappers.
- Builds the runtime library consumed by other libraries, including `libm2cor` and `libm2pim`, through header and module-path reuse.

## Risks
- The library has a very large manually maintained module list; omissions or order-related mistakes are easy to introduce.
- Mixed C/C++/Modula-2 compilation makes feature-flag coherence critical.
- `slibdir` is intentionally overridden to a gcc-version-specific path here rather than using `@slibdir@`, so behavior differs from sibling libraries.

## Test/build signals
- A correct build emits `libm2iso.la`, object files for all listed `.mod`, `.cc`, and `.c` sources, and a generated `SYSTEM.def`.
- Because `-lm` is linked explicitly, missing math library availability would surface here.
- Installation should populate `$(inst_libdir)/m2/m2iso/` with both definition and implementation modules.
