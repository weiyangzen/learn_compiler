# Research: sources/llvm-project/libcxx/include/__ranges/view_interface.h

## Purpose
Provides `std::ranges::view_interface`, the CRTP base supplying common convenience members for view types.

## Important APIs/Data Structures
`view_interface<_Derived>` requires `_Derived` to be a class and a range. It supplies derived `empty`, explicit `operator bool`, `data`, `size`, `front`, `back`, and subscript operations when concepts permit.

## Control Flow
Each member casts `*this` to `_Derived&` or `const _Derived&`, then delegates to `ranges::begin`, `ranges::end`, `ranges::empty`, `ranges::data`, `ranges::size`, or iterator operations. Availability is constrained per member so unsupported operations are not exposed.

## Dependencies
Uses range concepts/access CPOs, empty/data/size CPOs, iterator operations, derived/type traits, and `to_address`.

## Integration Points
Most view implementations in this group derive from it to avoid repeating convenience APIs and to satisfy standard view interface behavior.

## Risks
CRTP misuse can produce hard diagnostics. Constraints must prevent operations from appearing for ranges that cannot support them, especially `back` and `operator[]`. Implementations delegate to CPOs, so recursive or ill-formed customizations can surface here.

## Test/Build Signals
Available in C++20 and later. Tests should cover method availability by range category, const and non-const overloads, boolean conversion, contiguous data, sized size, front/back, and random-access subscript.
