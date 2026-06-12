# Research: sources/gcc/libvtv/testsuite/libvtv.cc/virtfunc-test.cc

## Purpose
This large testcase is a broad virtual-dispatch matrix over a complex multiple and virtual inheritance graph borrowed from GDB regression material. It is one of the richer semantic oracles in the VTV suite because it checks many expected return values rather than only crash/no-crash behavior.

## Important APIs/Data Structures
- The key hierarchy is described in the comment block: `V : VA, VB`, `A : virtual V`, `B : A`, `D : AD, virtual V`, `C : virtual V`, `E : B, virtual V, D, C`.
- Important functions are `init`, `test_calls`, and the `TEST(EXPR, EXPECTED)` macro that records failures.

## Control Flow
`init` seeds the object state. `main` then tweaks shared base fields in `e` and calls `test_calls`, which performs a long list of virtual calls through different static types (`A*`, `B*`, `D*`, `AD*`, `VB*`, etc.) and checks the expected results.

## Dependencies
It depends on `printf`, many C++ ABI corner cases, and compiler-generated VTV verification for virtual inheritance, multiple inheritance, and explicit base qualification (`pEe->D::vg()`).

## Integration Points
This file is one of the highest-value runtime tests because it validates both dispatch correctness and VTV acceptance across many object views in one run.

## Risks
- The test is old and heavily hand-built, so maintainers need to understand the inheritance graph before modifying any expected values.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
