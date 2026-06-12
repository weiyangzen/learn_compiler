# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/istreambuf_iterator/requirements/explicit_instantiation.cc

## Purpose
This libstdc++ testsuite file targets `istreambuf_iterator` and exercises its legacy iterator requirements contract. The specific check is the `explicit template instantiation viability` clause of the older iterator requirements suite.

## Important APIs/Data Structures
The most visible APIs and data structures are `istreambuf_iterator`. Helper types include `std`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path. Explicit instantiation statements cover `std::istreambuf_iterator<char>`, which means compilation of the template definition is the actual test surface.

## Control Flow
The file has almost no runtime flow; successful parsing and instantiation of the named class templates is the whole pass condition.

## Dependencies
Direct dependencies are the headers `<sstream>`, `<iterator>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro that turns semantic mismatches into test failures.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `istreambuf_iterator`. These requirement files are integration smoke tests: they confirm that legacy typedefs, inheritance, and explicit instantiation behavior still line up with the standard-facing adapter definitions consumed by older code.

## Risks
Explicit instantiation probes are brittle against missing declarations, incomplete definitions, or accidental visibility changes that only appear when templates are forced out of line.

## Test/Build Signals
DejaGNU marks this as a `compile` test and 1 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
