# Research: sources/gcc/libvtv/testsuite/libvtv.cc/nested_vcall_test.cc

## Purpose
This testcase performs a short chain of getter/setter virtual calls across two unrelated polymorphic classes. It checks that ordinary nested call patterns with small inlineable methods still behave under VTV.

## Important APIs/Data Structures
- The important APIs are `EtherCtrl::getSsap/setSsap` and `EtherFrameWithLLC::getSsap/setSsap`.

## Control Flow
`main` constructs one object of each class, writes a value through `EtherCtrl::setSsap`, reads it back with `getSsap`, forwards it into the frame object via another virtual setter, and finally reads the frame state again through a virtual getter.

## Dependencies
It depends on the C++ runtime and compiler-generated virtual-call checks.

## Integration Points
The testcase is a compact representative of everyday object-to-object virtual call chaining rather than an exotic inheritance shape.

## Risks
- There are no assertions on the final value, so the main regression signal is survival of the call chain rather than numerical validation.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
