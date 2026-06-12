# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function/cmp/cmp_neg.cc

## Purpose
Validates std::function intentional ill-formed or rejected usage in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `functional` and standard entities such as `function`. Local helper routines or test entry points include `test01`.

## Control Flow
This is an intentionally ill-formed compile test. The body instantiates or invokes the target API in a forbidden way, and the expected control path is compiler rejection at the marked `dg-error` sites rather than runtime execution.

## Dependencies
Direct header dependencies are `functional`.

## Integration Points
The test integrates directly with `functional` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. The checks touch both the public wrapper API and implementation-sensitive corners such as RTTI-free `target` access, SBO-sensitive moves, or deduction guides when present.

## Risks
Diagnostic-based expectations can be brittle because parser wording and instantiation backtraces change more easily than semantics. Many `std::function` regressions are representation-sensitive, so tests like this can miss allocator, SBO-size, or cross-translation-unit issues.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 2 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
