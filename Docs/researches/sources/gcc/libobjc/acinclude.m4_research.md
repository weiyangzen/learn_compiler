# Research: sources/gcc/libobjc/acinclude.m4

## Purpose
Collects the hand-maintained M4 includes needed to generate libobjc's configure machinery.

## Important APIs/Data Structures
The file is a sequence of `m4_include` directives for GCC config macros (`acx.m4`, `no-executables.m4`, `enable.m4`, `tls.m4`, `bitfields.m4`) and local libtool integration stubs.

## Control Flow
During aclocal/autoconf processing, these includes pull macro definitions into the configure generation context. The `ifelse(yes,no, [...])` block prevents an installed `libtool.m4` from being imported while still satisfying automake expectations.

## Dependencies
Depends on sibling `../config/*.m4` files and `../libtool.m4`.

## Integration Points
Feeds into `aclocal.m4` and ultimately `configure`/`Makefile.in` generation for libobjc.

## Risks
Because it is mostly include plumbing, the main risk is stale or incompatible macro selection during autotools regeneration.

## Test/Build Signals
Signal is purely build-time: successful `aclocal`/`autoconf` generation and correct `LIBTOOL` substitution downstream.
