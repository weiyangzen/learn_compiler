# Research: sources/gcc/libitm/testsuite/Makefile.in

## Purpose
Provides the generated makefile that drives libitm's DejaGNU-based testsuite execution and housekeeping.

## Important APIs/Data Structures
Contains substituted tool variables, `check-DEJAGNU`, `site.exp` generation, clean/distclean targets, and automake dependency metadata. `DEJATOOL`, `RUNTESTDEFAULTFLAGS`, and `EXTRA_DEJAGNU_SITE_CONFIG` are central test-control knobs.

## Control Flow
`check` routes to `check-DEJAGNU`, exports `srcdir` and `EXPECT`, verifies `runtest`, then runs the selected tool. `site.exp` is regenerated from make/configure variables plus optional extra fragments.

## Dependencies
Depends on automake/autoconf output, `configure.ac` substitutions, DejaGNU, Expect, and GCC's shared config macro set.

## Integration Points
This file is the operational entrypoint for all listed `libitm.c/*` tests. It also connects the testsuite to the configured compiler/build tree through `site.exp`.

## Risks
Generated files can drift from their `.am` source. Tool lookup failures degrade into warnings and skipped coverage rather than runtime failures.

## Test/Build Signals
The strongest signal is a successful `make check` path through `check-DEJAGNU`, plus creation of `.sum`, `.log`, and `site.exp`.
