# Research: sources/llvm-project/libcxx/include/__ranges/empty.h

## Purpose
Defines the C++20 `ranges::empty` customization point object for checking whether a range has no elements.

## Important APIs/Data Structures
The CPO chooses among member `empty()`, `ranges::size(t) == 0`, or `ranges::begin(t) == ranges::end(t)` for forward iterators.

## Control Flow
Overload order prefers `bool(t.empty())`, then size, then begin/end comparison. The begin/end fallback is constrained to forward iterators to preserve equality-preserving expectations.

## Dependencies
Uses class-or-enum support, iterator concepts, `ranges::access`, and `ranges::size`.

## Integration Points
Used by range algorithms and views such as segmented join helpers. It is part of the primitive CPO layer in namespace `ranges`.

## Risks
Member `empty()` priority means a type with a misleading member bypasses size or iterator checks. The begin/end fallback may evaluate begin twice in generic code through constraints and body. Sentinel equality must be valid and cheap enough for callers.

## Test/Build Signals
Tests should cover member-empty types, sized ranges, forward unsized ranges, input-only rejection for fallback, arrays through size, and noexcept propagation.
