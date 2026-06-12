# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/tuple/requirements/explicit_instantiation.cc

## Purpose
This compile-only test verifies that explicit instantiation of `std::tr1::tuple<short, int, double>` is accepted by the TR1 tuple implementation.

## Important APIs/Data Structures
Template instantiation or template-signature coverage is driven by `std::tr1::tuple<short, int, double>`. The exercised operations are `tuple`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
There is no runtime path here; the translation unit succeeds only if the explicit template instantiation compiles and links as required.

## Dependencies
Primary includes are `<tr1/tuple>`.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 container implementation, so failures usually implicate container API contracts, iterator rules, allocator propagation, or defect-regression behavior rather than unrelated runtime code.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile`.
- Success depends on the explicit instantiation statement compiling cleanly.
