# Research: sources/gcc/libvtv/testsuite/libvtv.cc/template-list2.cc

## Purpose
This testcase is a compact template-hierarchy destruction case. It allocates a `LagrangeEquidistant` object and explicitly calls its destructor through a templated helper to make sure nested template naming and base-class destructor dispatch do not confuse VTV.

## Important APIs/Data Structures
- Important types are `Subscriptor`, `Polynomial<double>`, and `LagrangeEquidistant`.
- `_MyDestroy` triggers explicit destructor dispatch.

## Control Flow
`main` allocates one `LagrangeEquidistant`, then calls `_MyDestroy(s1)` to run destruction without freeing storage.

## Dependencies
It depends on assertions, templates, and generated destructor code.

## Integration Points
This is a reduced version of the naming/destruction pattern also explored in `dup_name.cc`.

## Risks
- The program intentionally leaks storage after the explicit destructor call; that is acceptable here because only dispatch shape matters.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
