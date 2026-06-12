# Research: sources/gcc/libgrust/Makefile.am

## Purpose
Defines the Automake source for the `libgrust` subdirectory, primarily wiring recursive subdirectories and multilib-aware make variable forwarding for the Rust runtime/build pieces.

## Important APIs/Data Structures
Key variables are `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`, `AM_CFLAGS`, `TOP_GCCDIR`, `GCC_DIR`, `RUST_SRC`, `SUBDIRS`, `RUST_BUILDDIR`, and the large `AM_MAKEFLAGS` list forwarding toolchain and installation variables. It conditionally includes `libformat_parser` when `!TARGET_LIBRARY` and always includes `libproc_macro_internal`.

## Control Flow
There is no executable control flow, but build flow is defined by variable expansion and recursive make. The file ends by including `../multilib.am`, delegating multilib target generation and recursive `all/install/clean` behavior to shared GCC infrastructure.

## Dependencies
Depends on Automake syntax, GCC top-level variables, and `multilib.am`. The conditional `if !TARGET_LIBRARY` assumes configure-time logic defines that conditional for hosted vs target-library builds.

## Integration Points
This is the human-maintained source from which `Makefile.in` is generated. It integrates libgrust into GCC's recursive build, ensuring the Rust subcomponents inherit the same toolchain variables and multilib traversal as the rest of the tree.

## Risks
The long `AM_MAKEFLAGS` forwarding list is fragile; missing one variable can create hard-to-debug build skew between recursive layers. The conditionally omitted `libformat_parser` also means hosted and target-library builds can diverge subtly.

## Test/Build Signals
Build signals are the recursive subdir set and the inclusion of `multilib.am`. There are no run-time tests here; correctness is reflected in successful autoreconf/automake generation and subsequent recursive GCC builds.
