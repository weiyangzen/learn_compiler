# Research: sources/gcc/libstdc++-v3/testsuite/std/format/debug_nonunicode.cc

## Purpose
Re-runs the debug-formatting suite from `debug.cc` under a non-Unicode execution charset.

## Important APIs/Data Structures
Its only code-level API is the direct `#include "debug.cc"`, so it reuses every helper and assertion from that file under different compiler options.

## Control Flow
There is no local control flow; the included `debug.cc` translation unit provides `main` and all test helpers.

## Dependencies
The file depends on ISO-8859-1 iconv support and the compile options declared in its `dg-options` directives.

## Integration Points
This is a configuration wrapper that broadens charset coverage for the same debug-formatting implementation.

## Risks
Because behavior shifts with execution encoding, this wrapper can expose failures that the Unicode configuration masks; at the same time it is tightly coupled to `debug.cc` staying include-friendly.

## Test/Build Signals
The main signal is whether the reused runtime suite still passes when built with `-fexec-charset=ISO-8859-1`.
