# Research: sources/gcc/libstdc++-v3/testsuite/tr1/3_function_objects/headers/functional/synopsis.cc

## Purpose
Compile-only synopsis conformance check for `<tr1/functional>`. After including the header, the file redeclares the TR1 entities that the synopsis promises so missing or misnamed declarations surface as compile errors.

## Important APIs/Data Structures
The declarations cover `result_of`, binder traits, placeholders, `bad_function_call`, `function`, `swap`, and equality operators in `std::tr1`. Large `bind` and placeholder sections are left under `#if 0`, documenting but not enforcing implementation-defined pieces.

## Control Flow
There is no runtime path. Successful compilation proves that the header exposes the named templates and classes with compatible declarations in the expected namespace.

## Dependencies
This file includes `<tr1/functional>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This acts as a public-surface contract test for `<tr1/functional>`, independent of the runtime tests that validate behavior.

## Risks
Synopsis tests only validate name visibility and coarse signatures. They do not prove the declarations are fully usable, semantically correct, or ABI-compatible.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
