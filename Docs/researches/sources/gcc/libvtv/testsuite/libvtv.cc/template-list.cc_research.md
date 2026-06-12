# Research: sources/gcc/libvtv/testsuite/libvtv.cc/template-list.cc

## Purpose
This testcase exercises virtual calls on a heavily templated setup hierarchy without involving the standard streams. It focuses on template-instantiated base/derived virtual dispatch and on the difference between heap and stack allocation under the `NFAIL` conditional.

## Important APIs/Data Structures
- The core hierarchy is `SetUpBase<dim>` with concrete `SetUp<Traits, dim>` implementations returning `Function<dim>` values.

## Control Flow
In the default path `main` allocates a concrete `SetUp` object on the heap and calls the virtual `get_boundary_values()`. Under `NFAIL` it uses a stack object instead, changing the object-lifetime shape while leaving dispatch the same.

## Dependencies
It depends on templates, assertions, and compiler-generated VTV checks on the virtual methods.

## Integration Points
This is a simpler sibling of the iostream variant and isolates template-driven class hierarchy behavior from standard-library virtual dispatch.

## Risks
- The `NFAIL` branch changes ownership and call shape in a way that could hide heap-specific regressions if not exercised.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
