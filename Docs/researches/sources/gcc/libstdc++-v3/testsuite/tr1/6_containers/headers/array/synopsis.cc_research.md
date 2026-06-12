# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/headers/array/synopsis.cc

## Purpose
Checks that `<tr1/array>` exposes the expected primary declarations and tuple-interface declarations.

## Important APIs/Data Structures
Forward declarations for `array`, comparison operators, `swap`, `tuple_size`, `tuple_element`, and `get`.

## Control Flow
There is effectively no runtime control flow. Each file includes the public TR1 header and then restates the expected declarations inside `namespace std::tr1`, relying on compilation to prove that the names and templates are already present and compatible.

## Dependencies
Dependencies are `<tr1/array>` plus the public declarations those headers are required to export.

## Integration Points
These synopsis checks guard the documented public surface of TR1 headers rather than a specific implementation path. They are useful because declaration drift can break source compatibility even when the underlying container or helper still exists.

## Risks
Synopsis tests are shallow by design: they can detect missing or badly shaped declarations, but not incorrect semantics, complexity regressions, or hidden overload-resolution problems outside the named declarations.

## Test/Build Signals
DejaGnu directives are `dg-do compile `. All of these are compile-only acceptance tests.
