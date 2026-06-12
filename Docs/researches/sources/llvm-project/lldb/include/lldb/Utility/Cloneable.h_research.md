# Research: sources/llvm-project/lldb/include/lldb/Utility/Cloneable.h

## Purpose

`Cloneable.h` declares a CRTP helper implementing the virtual-constructor pattern for class hierarchies that clone to a shared pointer of the topmost base.

## Important APIs and Data Structures

- `Cloneable<Derived, Base>` inherits from `Base`.
- It forwards base constructors with `using Base::Base`.
- `Clone()` returns `std::shared_ptr<typename Base::TopmostBase>` by copy-constructing `Derived`.

## Control Flow

A derived class inherits from `Cloneable<Derived, Base>`. Calls to virtual `Clone()` perform a runtime dispatch to the CRTP override, assert at compile time that `Derived` inherits from the helper, and allocate a copy of the concrete derived object.

## Dependencies

The header depends on `<memory>` and `<type_traits>`.

## Integration Points

Any LLDB hierarchy that defines `TopmostBase` and a virtual `Clone()` can use this helper to avoid repetitive clone implementations.

## Risks

`Derived` must be copy-constructible and actually derive from the exact `Cloneable` instantiation. The static assertion occurs inside `Clone()` because `Derived` must be complete. Object slicing is avoided only when the CRTP pattern is used correctly at every derived layer.

## Test/Build Signals

Signals include successful cloning through base pointers, preserved dynamic type after clone, compile failures for invalid CRTP wiring, and correct constructor forwarding.
