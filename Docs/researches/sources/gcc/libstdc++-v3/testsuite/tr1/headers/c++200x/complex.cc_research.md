# Research: sources/gcc/libstdc++-v3/testsuite/tr1/headers/c++200x/complex.cc

## Purpose
This compile-only header test checks coexistence between modern C++ mode and the TR1 `<complex>` header surface.

## Important APIs/Data Structures
The exercised operations are `fabs`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
The translation unit relies on declarations and compile-time checks rather than an executable driver. the main success condition is that the selected `compile` path type-checks without additional runtime scaffolding.

## Dependencies
Primary includes are `<complex>`, `<tr1/cmath>`, `<tr1/complex>`. The file also depends on C++11-capable compilation for the targeted TR1/TR2 behavior.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 compatibility/header layer, making namespace exposure, duplicate declaration control, and forwarding declarations the main points of contact.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-options "-std=gnu++11"`.
- DejaGnu directive: `dg-do compile { target c++11 }`.
