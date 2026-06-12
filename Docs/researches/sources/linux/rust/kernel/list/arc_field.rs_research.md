# Research: sources/linux/rust/kernel/list/arc_field.rs

## Purpose
This file provides `ListArcField`, a field wrapper whose contents are owned by a specific `ListArc` permission. It supports types where one refcounted pointer has exclusive access to selected internal data even though other normal `Arc` references may exist.

## Important APIs/data structures
`ListArcField<T, ID>` stores `T` inside an `UnsafeCell`. `new` constructs the field, `get_mut` allows access while the outer object is uniquely owned, and `assert_ref`/`assert_mut` expose references when the caller proves shared or mutable access to the matching `ListArc<ID>`. `define_list_arc_field_getter!` generates methods whose receiver is `&ListArc<Self, ID>` or `&mut ListArc<Self, ID>`.

## Control flow
The wrapper itself performs no runtime tracking. Callers use `ListArc` ownership as the proof that accessing the field is valid. The getter macro obtains the field from `self`, then calls the appropriate unsafe assertion method to project the inner value.

## Dependencies
The file depends on `UnsafeCell` and `crate::list::ListArc`. It also assumes the `ListArc` uniqueness invariant established in `list/arc.rs`.

## Integration points
Objects that already use `ListArc` for intrusive list ownership can embed `ListArcField` to associate additional mutable state with that same unique permission. Generated getters are meant to live on the containing type and enforce the intended receiver shape.

## Risks
`assert_ref` and `assert_mut` are unsafe because the compiler cannot see the relationship between the outer `ListArc` and the field. A caller using the wrong `ID` or inventing mutable access without owning the matching `ListArc` can violate aliasing. The `Send` and `Sync` impls rely on `T: Send + Sync` and the `ListArc` permission discipline.

## Test/build signals
There are no local tests. Build signals are macro expansion of `define_list_arc_field_getter!`, successful type matching for `ListArcField<T, ID>`, and downstream compilation where generated methods are called through `ListArc` receivers.
