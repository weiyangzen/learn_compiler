# Research: sources/gcc/libstdc++-v3/testsuite/tr1/3_function_objects/headers/functional/using_namespace_std_tr1_placeholders.cc

## Purpose
Compile-only namespace import test for TR1 bind placeholders. It ensures user code can bring `std::tr1::placeholders` into scope with a `using namespace` declaration.

## Important APIs/Data Structures
The file depends on the placeholder namespace exported by `<tr1/functional>`, rather than on any specific placeholder object.

## Control Flow
Successful parsing of the `using namespace std::tr1::placeholders;` statement is the pass condition. No runtime code is needed.

## Dependencies
This file includes `<tr1/functional>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This is a minimal public-API visibility check for the placeholder namespace that bind expressions depend on.

## Risks
The test does not validate the presence or numbering of individual placeholders such as `_1` and `_2`; it only checks namespace availability.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
