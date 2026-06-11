# Research: sources/llvm-project/llvm/include/llvm/ADT/BitmaskEnum.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/BitmaskEnum.h`
Purpose: opt-in framework for treating enum types as typed bitmasks with overloaded bitwise operators.

Important symbols/configuration:
- `LLVM_MARK_AS_BITMASK_ENUM(LargestValue)` is the intrusive per-enum marker.
- `LLVM_DECLARE_ENUM_AS_BITMASK(Enum, LargestValue)` is the non-intrusive trait specialization form.
- `is_bitmask_enum` and `largest_bitmask_enum_bit` traits enable operator templates.
- `BitmaskEnumDetail` defines `~`, `|`, `&`, `^`, shifts, compound assignment, `!`, and `any`.
- `Mask<E>()` derives the legal mask from the next power of two above the largest enumerator.

Dependencies:
- Uses `STLForwardCompat`, `bit.h`, `MathExtras`, and type traits.

Integration role:
- Makes flag enums ergonomic across LLVM while preserving type safety and avoiding repetitive `static_cast`.
- Common in public/internal APIs that take option sets or feature masks.

Risks:
- All enum values must be non-negative and within the declared largest-bit envelope; assertions check this in `Underlying`.
- `LargestValue` must be the largest individual bit, not an arbitrary combined mask, or range checking/masking becomes misleading.
- ADL-based operator discovery requires `LLVM_ENABLE_BITMASK_ENUMS_IN_NAMESPACE()` outside `llvm`.

Study notes:
- The design is trait-driven and zero-runtime-cost.
- `BitWidth<E>` near the end exposes compile-time width of the declared bitmask space, which is useful when integrating with packed storage or serialization.
