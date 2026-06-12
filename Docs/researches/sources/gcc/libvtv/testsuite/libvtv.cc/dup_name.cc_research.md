# Research: sources/gcc/libvtv/testsuite/libvtv.cc/dup_name.cc

## Purpose
This testcase targets name collisions and nested template types that can lead to duplicated or confusing vtable-map symbol names. It also manually invokes destructors through template helpers to keep the virtual base cleanup path visible.

## Important APIs/Data Structures
- The important types are `Subscriptor`, `Polynomial<number>`, `LagrangeEquidistant`, and the nested `A<value>::Nested` class.
- `_MyDestroy` performs explicit destructor calls without deallocation.

## Control Flow
`main` first constructs a plain `LagrangeEquidistant` and destroys it via `_MyDestroy`, then repeats the pattern indirectly through two different `A<...>` template instantiations whose nested classes inherit from the same polymorphic base chain.

## Dependencies
It depends on assertions, templates, inheritance, and compiler-generated VTV metadata for classes whose mangled names differ only by template context.

## Integration Points
The testcase is about symbol uniqueness in compiler-emitted VTV support objects rather than about runtime APIs like `__VLTRegisterPair` directly.

## Risks
- Manual destructor calls mean memory is intentionally leaked; the success condition is destructor dispatch and counter behavior, not ownership hygiene.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
