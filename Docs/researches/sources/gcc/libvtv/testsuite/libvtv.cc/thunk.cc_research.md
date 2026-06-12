# Research: sources/gcc/libvtv/testsuite/libvtv.cc/thunk.cc

## Purpose
This testcase verifies virtual dispatch through a non-primary base subobject that requires an adjusting thunk. Passing `C` and `D` objects as `B*` forces the call to `access()` through a base offset rather than the most-derived object address.

## Important APIs/Data Structures
- The important hierarchy is `A`, `B`, `C : A, B`, `D : C`.
- `use(B*)` is the key helper because it dispatches through the `B` subobject.

## Control Flow
`main` constructs `C` and `D`, then calls `use(&c)` and `use(&d)`. Each call must adjust the pointer correctly and dispatch to the overriding `access()` implementation in the most-derived object.

## Dependencies
It depends on assertions and compiler-generated thunks plus VTV checks.

## Integration Points
This is a focused regression for the interaction between VTV verification and C++ ABI thunks used in multiple inheritance.

## Risks
- Thunk-related failures often present as valid-object misverification rather than obvious bad code generation, which makes this small targeted case useful.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
