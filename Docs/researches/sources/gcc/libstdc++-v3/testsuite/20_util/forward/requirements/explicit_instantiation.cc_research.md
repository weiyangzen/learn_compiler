# Research: sources/gcc/libstdc++-v3/testsuite/20_util/forward/requirements/explicit_instantiation.cc

## Purpose
Validates std::forward explicit-instantiation validity in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on cv-ref propagation and forwarding category rules.

## Important APIs/Data Structures
Primary surface area comes from `utility` and standard entities such as none.

## Control Flow
Control flow is minimal and test-oriented: the file sets up probe declarations, invokes the target API, and relies on compile-time assertions, diagnostics, or simple execution to determine success.

## Dependencies
Direct header dependencies are `utility`.

## Integration Points
The test integrates directly with `utility` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It is primarily an interface contract test for template argument deduction and reference preservation, which downstream perfect-forwarding utilities rely on.

## Risks


## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
