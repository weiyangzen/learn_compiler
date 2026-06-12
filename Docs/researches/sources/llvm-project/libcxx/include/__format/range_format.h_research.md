# Research: sources/llvm-project/libcxx/include/__format/range_format.h

## Purpose
This C++23 header defines libc++'s default `format_kind<R>` classification for input ranges. That classification decides whether a range formats as a sequence, set, map, or is disabled.

## Important APIs/Data Structures
The only core API is the constrained variable template `format_kind<_Rp>`, enabled for cvref-free `ranges::input_range` types. It returns a `range_format` enum value defined in the format forward declarations.

## Control Flow
The variable template is initialized by a constexpr lambda following `[format.range.fmtkind]`: self-recursive ranges whose element type is the range itself are disabled; ranges with `key_type` and pair-like elements plus `mapped_type` are maps; ranges with `key_type` but no qualifying mapped pair are sets; all remaining input ranges are sequences.

## Dependencies
It depends on `same_as`, `ranges::input_range`, `remove_cvref_t`, `__format/fmt_pair_like.h`, and `__fwd/format.h`.

## Integration Points
`range_default_formatter.h` consumes `format_kind<_Rp>` when selecting `__range_default_formatter`. Users and library components can specialize `format_kind` for custom behavior consistent with the standard.

## Risks
The classification is entirely compile-time and concept-based; mistakes can route a type to the wrong formatter specialization or enable recursive formatting. The `key_type`/`mapped_type` heuristic must match standard wording and pair-like detection.

## Test/Build Signals
C++23 tests should cover vector-like ranges, map-like containers, set-like containers, recursive/self ranges, cvref constraints, and custom `format_kind` specializations.
