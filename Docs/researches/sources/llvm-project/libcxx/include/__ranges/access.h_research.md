# Research: sources/llvm-project/libcxx/include/__ranges/access.h

## Purpose
Defines the C++20 `ranges::begin`, `end`, `cbegin`, and `cend` customization point objects plus `ranges::iterator_t`. It centralizes how range iteration starts and stops.

## Important APIs/Data Structures
The header defines `__can_borrow`, member and ADL detection concepts for `begin` and `end`, inline CPO objects in `ranges::__cpo`, and alias `iterator_t`. Array overloads return raw pointers and reject incomplete element types.

## Control Flow
`ranges::begin` tries arrays first, then borrowed member `.begin()`, then borrowed unqualified `begin(t)` found by ADL. `ranges::end` mirrors that ordering with sentinels. `cbegin` and `cend` cast the argument to const lvalue or const rvalue and delegate to `ranges::begin` or `ranges::end`.

## Dependencies
Uses iterator concepts, readable traits, `enable_borrowed_range`, class-or-enum detection, reference traits, `declval`, and `_LIBCPP_AUTO_CAST`.

## Integration Points
Almost every ranges header in this subset depends on these CPOs. `__can_borrow` enforces dangling protection for rvalue ranges unless they opt in through `enable_borrowed_range`.

## Risks
Subtle overload ordering affects conformance and ADL behavior. Borrowed-range checks can reject valid-looking rvalues by design. Incomplete arrays are intentionally blocked through `sizeof` requirements.

## Test/Build Signals
Compile tests should cover arrays, member begin/end, ADL begin/end, borrowed and non-borrowed rvalues, const begin/end, incomplete arrays, and sentinel compatibility failures.
