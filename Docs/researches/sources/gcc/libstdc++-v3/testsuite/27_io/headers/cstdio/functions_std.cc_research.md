# Research: sources/gcc/libstdc++-v3/testsuite/27_io/headers/cstdio/functions_std.cc

## Purpose
This file checks C stdio header exposure. Depending on the directives, it either confirms the standard names are present in namespace `std` or that an unsupported mode produces the expected diagnostic.

## Important APIs/Data Structures
Key surfaced names in this file include `clearerr`, `tmpfile`, `fgets`, `fscanf`, `gets`, `rename`, `fclose`, `fopen`, `fseek`, `perror`, `rewind`, `tmpnam`, and 29 more.
The include set shows the test boundary: `<cstdio>`.

## Control Flow
This is a compile-only test with no runtime path. The build succeeds when the header declarations, type aliases, overload set, or conversion expression remain well-formed in this standard mode.

## Dependencies
Direct includes: `<cstdio>`

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `.

## Risks
Header synopsis tests are brittle when declarations move, when names are conditionally removed by language mode, or when implementation detail leaks change lookup behavior.

## Test/Build Signals
Test mode: compile; language mode: default testsuite mode. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
