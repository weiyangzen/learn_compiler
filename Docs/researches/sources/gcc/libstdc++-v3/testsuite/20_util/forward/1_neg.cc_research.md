# Research: sources/gcc/libstdc++-v3/testsuite/20_util/forward/1_neg.cc

## Purpose
Validates std::forward intentional ill-formed or rejected usage in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on cv-ref propagation and forwarding category rules.

## Important APIs/Data Structures
Primary surface area comes from `memory`, `utility` and standard entities such as `forward`, `shared_ptr`. Local data carriers and probe types include `T`, `A1`, `A2`, `A`. Local helper routines or test entry points include `factory`, `g`.

## Control Flow
This is an intentionally ill-formed compile test. The body instantiates or invokes the target API in a forbidden way, and the expected control path is compiler rejection at the marked `dg-error` sites rather than runtime execution.

## Dependencies
Direct header dependencies are `memory`, `utility`.

## Integration Points
The test integrates directly with `memory` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It is primarily an interface contract test for template argument deduction and reference preservation, which downstream perfect-forwarding utilities rely on.

## Risks
Diagnostic-based expectations can be brittle because parser wording and instantiation backtraces change more easily than semantics.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 2 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
