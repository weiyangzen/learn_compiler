# Research: sources/gcc/libgm2/libm2min/Makefile.am

## Purpose
This automake file defines the minimal runtime library `libm2min`. It builds a stripped-down Modula-2 runtime from just `M2RTS.mod`, `SYSTEM.mod`, and the native `libc.c` stubs, with compilation flags tuned to avoid exceptions and scaffolding.

## Important APIs/data structures
- Library target: `toolexeclib_LTLIBRARIES = libm2min.la`.
- Source inventories: `M2DEFS`, `M2MODS`, `libm2min_la_SOURCES`.
- Minimal-runtime flags: `libm2min_la_M2FLAGS` includes `-fno-exceptions`, `-fno-m2-plugin`, `-fno-scaffold-dynamic`, `-fno-scaffold-main`.
- Generated file rule: `SYSTEM.def: Makefile` using `makeSystem`.
- Installation target: `M2LIBDIR = /m2/m2min/`.

## Control flow
The file computes multilib-aware install paths, then builds `libm2min.la` from two Modula-2 modules and `libc.c`. `SYSTEM.def` is generated using `makeSystem` with `-fpim` and with `GM2_FOR_TARGET -fno-exceptions` passed through. `.mod.lo` compilation uses the target GM2 compiler, while the native `libc.c` source relies on the default automake/libtool machinery. The install rule copies `.def` and `.mod` files into the minimal runtime module directory.

## Dependencies
- Configure substitutions and multilib variables from `configure.ac`.
- `gm2-libs-min` and `gm2-libs` source trees.
- `makeSystem` helper script.
- Libtool, GM2 target compiler, and the host C compiler.

## Integration points
- Builds the `libc.c` stubs analyzed separately in this work item.
- Produces a minimal runtime variant that likely supports bootstrapping or constrained environments.
- Installs modules under `/m2/m2min/`, distinct from the fuller PIM/ISO runtime trees.

## Risks
- The build intentionally disables several runtime features; code expecting normal scaffolding or exception behavior may not work against this library.
- The `SYSTEM.def` recipe emits a diagnostic `echo`, which is helpful for debugging but suggests this target has historically been fragile.
- The native `libc.c` implementation is only stubs, so runtime use outside the expected narrow context could fail catastrophically.

## Test/build signals
- A valid build produces `libm2min.la`, `M2RTS.lo`, `SYSTEM.lo`, `libm2min_la-libc.lo`, and a generated `SYSTEM.def`.
- The `makeSystem` invocation is the critical build step; failures there block the whole minimal runtime.
- Installation should copy `libc.def`, `M2RTS.def`, `SYSTEM.def`, and the two `.mod` files into `$(inst_libdir)/m2/m2min/`.
