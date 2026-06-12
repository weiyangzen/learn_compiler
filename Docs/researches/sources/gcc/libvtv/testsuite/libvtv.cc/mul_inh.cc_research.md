# Research: sources/gcc/libvtv/testsuite/libvtv.cc/mul_inh.cc

## Purpose
This minimal testcase exercises a plain multiple-inheritance layout with virtual destructors. Its purpose is mostly to ensure that simply creating a global object of a multiply inherited type does not confuse the generated VTV registration and verification data.

## Important APIs/Data Structures
- The hierarchy is `A`, `B`, `C : A`, and `D : C, B`.
- The only runtime operation is printing the address of the global `D d`.

## Control Flow
A global `D` instance is constructed before `main`. `main` then prints its address and exits, letting normal static destruction run later.

## Dependencies
It depends on `printf`, static initialization, and compiler-generated VTV registration for the involved classes.

## Integration Points
The file lives in the runtime suite as a smoke test for class-layout cases where the interesting work happens before any explicit virtual call in source.

## Risks
- There are no assertions and no explicit calls through base pointers, so the test is mainly looking for crashes during init/fini rather than semantic mismatches.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
