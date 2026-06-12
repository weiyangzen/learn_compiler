# Research: sources/gcc/libstdc++-v3/include/bits/monostate.h

## Purpose
`bits/monostate.h` defines `std::monostate`, the empty tag type used by `std::variant` and also re-exported through `<utility>`-adjacent interfaces. It exists to provide a first alternative or sentinel value with total ordering and hashing support.

## Important APIs/Data Structures
- `struct monostate { };`
- Equality and ordering operators for all language modes supported by the header.
- `std::hash<monostate>` specialization returning a fixed magic hash value.

## Control Flow
- The whole header is gated by `__glibcxx_variant`; if variant support is off, nothing is declared.
- In C++20 and later with three-way comparison support, ordering collapses to `operator<=>` returning `strong_ordering::equal`.
- In earlier modes, the relational operators are spelled out explicitly and all encode the same invariant: every `monostate` compares equal.
- Hashing is trivial and stateless: `operator()` always returns the same constant.

## Dependencies
- `bits/version.h` for feature gating.
- `bits/functional_hash.h` for the `hash` primary template and conventions.
- `<compare>` in C++20 builds for `strong_ordering`.

## Integration Points
- Used by `std::variant` as a zero-payload alternative.
- Hash support lets `monostate` participate in unordered containers when wrapped in larger structures.
- The comparison operators make it compatible with generic algorithms requiring equality or total ordering.

## Risks
- The fixed hash value is correct but intentionally non-discriminating; large numbers of `monostate` keys only work because they are all semantically identical.
- Conditional exposure under `__glibcxx_variant` means consumers must not assume the type exists in configurations without variant support.
- Cross-version behavior depends on which comparison model is active, although the semantics are intentionally identical.

## Test/Build Signals
- Useful tests check equality, ordering, and hash stability across standard modes.
- Build signals hinge on feature macros: the type should appear only when variant support is enabled.
- Because the implementation is tiny and inline, regressions are likely to be API-surface or feature-gating mistakes rather than runtime bugs.
