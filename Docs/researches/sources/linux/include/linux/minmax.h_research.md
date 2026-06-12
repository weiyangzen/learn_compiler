# Research: sources/linux/include/linux/minmax.h

## Purpose
This header implements kernel min/max/clamp/swap/range helper macros with single-evaluation behavior and strong compile-time signedness checking.

## Important APIs/Data Structures
Public macros include `min`, `max`, `umin`, `umax`, `min3`, `max3`, `min_t`, `max_t`, `min_not_zero`, `clamp`, `clamp_t`, `clamp_val`, `min_array`, `max_array`, `in_range`, `swap`, and low-level constant-oriented `MIN`/`MAX` variants. Internal helpers include `__sign_use`, `__types_ok`, `__careful_cmp`, and `__careful_clamp`.

## Control Flow
Most macros create unique temporaries, validate compatible signedness with `BUILD_BUG_ON_MSG`, then evaluate the comparison or clamp expression. Array helpers iterate backward over non-empty arrays. `in_range` selects 32-bit or 64-bit arithmetic based on operand sizes.

## Dependencies
It includes build bug, compiler, const, and types headers. It relies on GNU C extensions such as statement expressions, `typeof`, `auto`, `__builtin_choose_expr`, and unique IDs.

## Integration Points
These macros are foundational utility APIs used across kernel code for safe comparisons, bounds clamping, range checks, and value swapping.

## Risks
The type checks are intentionally strict and can break questionable signed/unsigned comparisons. `min_array` and `max_array` require nonzero length. `MIN`/`MAX` evaluate arguments multiple times and are only appropriate for obvious constants.

## Test/Build Signals
The most important signal is compilation: valid mixed constant cases should compile, unsafe signedness should fail, and constant low-greater-than-high clamps should fail. Runtime tests should cover side-effect single evaluation and `in_range` overflow semantics.
