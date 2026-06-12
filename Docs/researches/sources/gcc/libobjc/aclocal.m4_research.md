# Research: sources/gcc/libobjc/aclocal.m4

## Purpose
Stores the generated macro bundle consumed by libobjc's `configure` generation.

## Important APIs/Data Structures
Contains automake/autoconf macros such as `AM_CONDITIONAL`, `AM_MAINTAINER_MODE`, `_AM_PROG_CC_C_O`, and a long tail of included libtool/GCC config macro definitions.

## Control Flow
Autotools reads this file during `configure` generation. The macros define conditional substitution behavior, maintainer-mode handling, compiler capability probes, and macro inclusion boundaries.

## Dependencies
Generated from `acinclude.m4`, automake, libtool, and GCC config macro inputs.

## Integration Points
Acts as the expanded configure-time substrate for libobjc's `Makefile.in` and configure script regeneration.

## Risks
Being generated, it is easy to treat as authoritative when the real source of truth is `acinclude.m4` plus external macro files. Manual edits are fragile and likely to be overwritten.

## Test/Build Signals
Successful regeneration of `configure` and `Makefile.in` is the practical signal. The copyright header and generated format show it is not hand-maintained source.
