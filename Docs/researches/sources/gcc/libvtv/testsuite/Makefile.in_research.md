# Research: sources/gcc/libvtv/testsuite/Makefile.in

## Purpose
This generated Automake file is the concrete `make` surface for the DejaGNU testsuite. It expands the tiny `Makefile.am` template into all standard Automake targets plus the `check-DEJAGNU` and `site.exp` machinery.

## Important APIs/Data Structures
- Important generated targets are `check-DEJAGNU`, `site.exp`, `check`, and the standard Automake clean/install phony rules.
- Key substitutions are `libvtv_builddir`, `libvtv_srcdir`, `EXPECT`, `RUNTEST`, `RUNTESTDEFAULTFLAGS`, and the build/host/target triplets written into `site.exp`.

## Control Flow
The central execution path is `check -> check-am -> check-DEJAGNU`. `check-DEJAGNU` exports `srcdir` and `EXPECT`, verifies that `runtest` is available, and then runs the configured DejaGNU tool.
`site.exp` is synthesized on demand from the configured build metadata and any extra DejaGNU site fragments.

## Dependencies
It depends on Automake output, DejaGNU, configure substitutions, and the GCC top-level build layout.

## Integration Points
This file is the entry point that turns the VTV test directories into a real `make check` target. The `.exp` files in subdirectories depend on the environment it writes into `site.exp`.

## Risks
- It is generated, so direct edits would be overwritten by Automake.
- Diagnosis is spread across generated boilerplate and external `.exp` files; build breakage here often means a configure problem upstream rather than a logic problem in the testcases.

## Test/Build Signals
This is generated build glue. The relevant signal is that `configure` substitution produces a working `make check`/`make clean` surface rather than any direct runtime behavior.
