# Research: sources/gcc/libvtv/testsuite/libvtv.cc/virtual_inheritance.cc

## Purpose
This testcase targets virtual inheritance specifically. It verifies both a normal override through a derived object and an override of a virtual-base method through a shared `V` subobject.

## Important APIs/Data Structures
- The hierarchy is `V`, `A : virtual V`, `B : virtual V`, `C : A, B`, `D : A, B`.
- `use(B*)` and `v_use(V*)` are the key call helpers.

## Control Flow
`main` constructs `C` and checks that the inherited `V::access_vv()` result is seen through `V*`, then constructs `D` and checks that `D::access_vv()` overrides the virtual-base method when viewed through `V*`.

## Dependencies
It depends on assertions and VTV handling for virtual-base pointer and vtable shapes.

## Integration Points
This is a targeted companion to `thunk.cc` and `virtfunc-test.cc`, narrowing focus to virtual inheritance without the larger mixed graph.

## Risks
- The test only exercises one method on the shared virtual base, so it is a narrow regression guard rather than exhaustive coverage.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
