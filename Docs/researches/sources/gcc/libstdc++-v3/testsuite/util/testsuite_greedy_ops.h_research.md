# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_greedy_ops.h

## Purpose
Defines intentionally over-broad operator templates in `greedy_ops` to expose overload-resolution bugs, especially cases where library code accidentally picks unrelated operators because it is too permissive.

## Important APIs/data structures
- Marker type `greedy_ops::X`.
- Generic relational operators `==`, `!=`, `<`, `<=`, `>`, `>=` returning `X` for any `T`.
- Generic `operator+(T, std::size_t)` returning `T`.
- Commented-out `operator-` and reverse `operator+` variants show additional overloads that can be enabled if needed.

## Control flow
- No runtime logic beyond returning trivial values.
- The value of the file is in making ill-formed or ambiguous overload selections visible during compilation.

## Dependencies
- `<cstddef>`.

## Integration points
- Included by tests that need a hostile namespace full of greedy operators to ensure library templates use constrained or intended expressions.

## Risks
- Pulling this namespace into broad scope can break unrelated code very easily.
- Results are synthetic and not semantically meaningful; they are only useful for overload-resolution probing.

## Test/build signals
- Tiny header, primarily compile-time.
- Presence of commented extra operators suggests tests sometimes tune aggressiveness depending on the bug being targeted.
