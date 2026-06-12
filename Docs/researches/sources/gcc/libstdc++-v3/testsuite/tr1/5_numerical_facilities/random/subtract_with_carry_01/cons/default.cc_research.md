# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/subtract_with_carry_01/cons/default.cc

_Specification anchor in source: 5.1.4.4 class template subtract_with_carry_01 [tr.rand.eng.sub1]_

## Purpose
This file is a run-time conformance test for TR1 `subtract_with_carry_01<float, 24, 10, 24>` engine, focused on default constructor behavior. It exercises the constructor form named by the path and checks either the published range/first value or simply that the overload is accepted.

## Important APIs/Data Structures
- Primary type under test: TR1 `subtract_with_carry_01<float, 24, 10, 24>` engine.
- The primary object is default-constructed.
- `min()` and `max()` are queried to confirm the published output domain.
- `operator()` is invoked once when the file checks a specification-defined first result.

## Control Flow
- `test01` constructs the target engine with no arguments.
- The body checks range publication and, for engine cases, the first generated value from the default seed/state.
- A simple `main` dispatches `test01` and returns 0 on success.

## Dependencies
- Depends on `<tr1/random>` for the TR1 random engine/distribution declarations.
- Uses `testsuite_hooks.h` for the `VERIFY` assertion macro in runtime cases.
- Uses `_GLIBCXX_USE_C99_MATH_TR1` to choose between `std::tr1::ldexp` and `std::pow` in floating engine checks.

## Integration Points
- Connects directly to the `<tr1/random>` API surface that libstdc++ publishes for TR1 consumers.
- Acts as one member of a broader constructor test matrix; comparison, serialization, constants, and predefined-sequence tests live in neighboring files.

## Risks
- The file samples only the initial state, so long-run sequence quality is not covered.
- A change that preserves the first value but breaks later transitions would escape this test.

## Test/Build Signals
- Build mode inferred from the file body: run-time.
- No explicit `dg-do` directive is present; the file carries a normal `main`-based runtime shape.
