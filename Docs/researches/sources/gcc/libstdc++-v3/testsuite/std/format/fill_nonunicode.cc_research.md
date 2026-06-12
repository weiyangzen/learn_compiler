# Research: sources/gcc/libstdc++-v3/testsuite/std/format/fill_nonunicode.cc

## Purpose
Reuses the fill-character parser suite from `fill.cc` under ISO-8859-1 execution encoding.

## Important APIs/Data Structures
Like the debug wrapper, its only local mechanism is `#include "fill.cc"`, so the APIs under test are inherited from that file.

## Control Flow
There is no local control flow; the included file supplies all helpers and `main`.

## Dependencies
It depends on iconv support for ISO-8859-1 and the testsuite `no_pch`/execution-charset directives.

## Integration Points
This wrapper broadens coverage for fill parsing across execution encodings without duplicating the test body.

## Risks
Behavior changes are expected between Unicode and non-Unicode runs, so the wrapper is tightly bound to the conditional logic inside `fill.cc`.

## Test/Build Signals
The signal is whether the reused runtime suite still passes under `-fexec-charset=ISO-8859-1`.
