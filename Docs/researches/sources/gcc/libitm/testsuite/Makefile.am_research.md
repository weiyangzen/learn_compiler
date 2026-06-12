# Research: sources/gcc/libitm/testsuite/Makefile.am

## Purpose
Declares the source Automake input for the libitm testsuite.

## Important APIs/Data Structures
Defines `AUTOMAKE_OPTIONS = foreign dejagnu`, derives `gcc_version`, and locates `EXPECT`, `_RUNTEST`, and `RUNTEST`.

## Control Flow
There is little logic here: it parameterizes how automake should generate `Makefile.in` and how DejaGNU/Expect are found when tests run.

## Dependencies
Depends on top-level substitution variables such as `@get_gcc_base_ver@`, `top_srcdir`, `top_builddir`, and the presence of DejaGNU/Expect.

## Integration Points
Feeds directly into `testsuite/Makefile.in`, which expands these definitions into runnable `check-DEJAGNU` rules.

## Risks
This file is small but build-critical. Wrong tool discovery or Automake flags would break generated testsuite plumbing rather than runtime code.

## Test/Build Signals
Its only job is build/test orchestration. Successful regeneration of `Makefile.in` and working `runtest` invocation are its main signals.
