# Research: sources/gcc/libstdc++-v3/testsuite/tr1/8_c_compatibility/complex/functions.cc

## Purpose
This compile-time TR1 compatibility test probes the additional declarations exported from `<tr1/complex>`.

## Important APIs/Data Structures
Key aliases in the file include `cmplx_type = std::complex<T>`. The exercised operations are `acos`, `asin`, `atan`, `acosh`, `asinh`, `atanh`, `fabs`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
The source is centered on `test01()`. the main success condition is that the selected `compile` path type-checks without additional runtime scaffolding.

## Dependencies
Primary includes are `<tr1/complex>`.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 compatibility/header layer, making namespace exposure, duplicate declaration control, and forwarding declarations the main points of contact.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile`.
