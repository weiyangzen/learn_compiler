# Research: sources/gcc/libstdc++-v3/testsuite/20_util/exchange/noexcept.cc

## Purpose
Validates std::exchange noexcept propagation in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on assignment/move based `noexcept` deduction.

## Important APIs/Data Structures
Primary surface area comes from `utility` and standard entities such as `exchange`, `declval`, `move`. Local data carriers and probe types include `X`, `Y`, `Z`.

## Control Flow
The file is almost entirely compile-time. It forms candidate types or expressions and lets 5 `static_assert` checks accept or reject the test without a runtime path.

## Dependencies
Direct header dependencies are `utility`.

## Integration Points
The test integrates directly with `utility` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. The file targets libstdc++'s extension choice for `noexcept`, so it guards a library-specific integration detail rather than only the ISO minimum.

## Risks


## Test/Build Signals
assertion counts: 5 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
