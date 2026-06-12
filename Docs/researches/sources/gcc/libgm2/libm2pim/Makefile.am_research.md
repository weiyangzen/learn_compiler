# Research: sources/gcc/libgm2/libm2pim/Makefile.am

## Purpose
This automake file defines the main PIM-style GNU Modula-2 runtime library `libm2pim`. It builds a large set of core Modula-2 modules plus multiple native bridge sources, including `CFileSysOp.cc`, and installs the runtime interfaces for compiler consumption.

## Important APIs/data structures
- Conditional target: `if BUILD_PIMLIB`, `toolexeclib_LTLIBRARIES = libm2pim.la`.
- Large source inventories: `M2MODS`, `M2DEFS`, `libm2pim_la_SOURCES`.
- Build flags: `libm2pim_la_CFLAGS`, `libm2pim_la_M2FLAGS`, `libm2pim_la_LINK`.
- Generated source prerequisite: `SYSTEM.def: Makefile` via `makeSystem`.
- Installation target: `M2LIBDIR = /m2/m2pim/`.

## Control flow
When enabled, the makefile builds `libm2pim.la` from many Modula-2 modules and a set of C/C++ helper sources such as `UnixArgs.cc`, `Selective.cc`, `errno.cc`, `wrapc.cc`, `target.c`, and `CFileSysOp.cc`. `SYSTEM.def` is generated first, and `.mod.lo` compilation explicitly depends on it. C++ helper files compile through the `.cc.lo` rule with the shared include path set. Installation copies the `.def` and `.mod` artifacts from either the build tree or the source tree into the multilib runtime directory.

## Dependencies
- Configure substitutions from `configure.ac`.
- `gm2-libs` and `gm2-libs-iso` source trees.
- `makeSystem` helper script.
- Libtool, C/C++ compilers, and the target GM2 compiler.

## Integration points
- Builds the `CFileSysOp.cc` bridge analyzed in this work item.
- Supplies the PIM runtime registration API consumed by other libraries such as `libm2cor` and `libm2log`.
- Installs the broadest core module surface under `/m2/m2pim/`, making it a foundational runtime layer.

## Risks
- The source inventories are long and manually maintained, which increases drift risk.
- The library mixes many native bridge sources with a large Modula-2 body, so build failures can arise from either language toolchain.
- `COROUTINES.mod` is explicitly removed in favor of the ISO implementation, which means PIM/ISO coupling is intentional and must remain consistent.

## Test/build signals
- A healthy build produces `libm2pim.la`, a generated `SYSTEM.def`, and object files for every listed native and Modula-2 source.
- Because sibling libraries depend on this runtime, successful downstream builds of `libm2log` and `libm2cor` are indirect signals that this makefile's outputs are correct.
- Installation should populate `$(inst_libdir)/m2/m2pim/` with the complete module and definition set.
