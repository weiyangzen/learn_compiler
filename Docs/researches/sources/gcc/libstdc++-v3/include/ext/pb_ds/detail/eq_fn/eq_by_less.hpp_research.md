# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/eq_fn/eq_by_less.hpp

## Purpose
- Builds an equality predicate from a strict weak ordering comparator.
- Allows PBDS components that need equality to reuse tree-style ordering policies.

## Important APIs/Data Structures
- `eq_by_less<Key, Cmp_Fn>` privately inherits `Cmp_Fn` and exposes `operator()(lhs, rhs)`.

## Control Flow
- For a pair of keys it checks `lhs < rhs` and `rhs < lhs`; equality is defined as neither direction being strictly less.

## Dependencies
- Depends primarily on the comparator contract of `Cmp_Fn`; if the comparator is not a strict weak ordering, the induced equality is unsound.
- Includes: utility, functional, vector, assert.h, ext/pb_ds/detail/types_traits.hpp.

## Integration Points
- Useful as an adapter between ordered policies and code paths that expect an equivalence relation.

## Risks
- Comparator inconsistencies propagate directly into equality inconsistencies.
- Private inheritance means stateful comparators are embedded in the adapter object rather than referenced externally.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Macro conditions visible in the file include: PB_DS_EQ_BY_LESS_HPP.
- Source size is 69 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
