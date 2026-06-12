# Research: sources/llvm-project/libcxx/include/__ranges/all.h

## Purpose
Defines `views::all` and `views::all_t`, the standard adaptor that converts a viewable range into a view.

## Important APIs/Data Structures
The CPO `ranges::views::__all::__fn` is a range adaptor closure with overloads for existing views, `ref_view`, and `owning_view`. `all_t<_Range>` aliases the result type of `views::all`.

## Control Flow
If the decayed input is already a view, the CPO forwards it. Otherwise it attempts to construct a `ref_view` for lvalue-like ranges. If that is not viable, it constructs an `owning_view` from the forwarded range.

## Dependencies
Depends on range concepts, `access`, `owning_view`, `ref_view`, range adaptor infrastructure, perfect forwarding helpers, and `_LIBCPP_AUTO_CAST`.

## Integration Points
Nearly every view adaptor in this subset uses `views::all_t` in deduction guides to normalize user input into a stored view type.

## Risks
Overload ordering determines ownership semantics and dangling behavior. `owning_view` fallback must only participate when construction is valid. Forwarding existing views preserves value category, so accidental extra copies would be observable.

## Test/Build Signals
Tests should cover existing views, lvalue containers yielding `ref_view`, movable non-view ranges yielding `owning_view`, non-viewable rejected ranges, pipe closure behavior, and `all_t` aliases.
