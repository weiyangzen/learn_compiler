# Research: sources/llvm-project/llvm/include/llvm/ADT/DynamicAPInt.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DynamicAPInt.h`
Purpose: dynamic signed arbitrary-precision integer with a fast inline `int64_t` path and fallback to `detail::SlowDynamicAPInt`. Key mechanics are union-based small/large storage, tag stealing via `ValLarge.Val.BitWidth == 0`, aggressive `always_inline` arithmetic/comparison operators, conversions to/from `APInt` and `int64_t`, and helpers like `abs`, `ceilDiv`, `floorDiv`, `gcd`, `lcm`, and `mod`; it depends on `APInt`, `SlowDynamicAPInt`, and overflow/math helpers. Risks/study notes: the representation relies on layout assumptions validated elsewhere by `static_assert_layout()`, many ABI methods (`hash_value`, `print`, `dump`) are only declared here, and overflow fallback often reconstructs full slow integers, so the small/large boundary is performance-critical.
