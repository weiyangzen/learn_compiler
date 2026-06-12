# Research: sources/linux/rust/kernel/list/impl_list_item_mod.rs

## Purpose
This file contains helper traits and macros for safely implementing the unsafe `ListItem` trait used by intrusive lists. It lets users declare where the embedded list links live, instead of hand-writing pointer arithmetic.

## Important APIs/data structures
`HasListLinks<ID>` exposes a raw pointer to a `ListLinks<ID>` field. `HasSelfPtr<T, ID>` marks layouts where the links are inside a `ListLinksSelfPtr<T, ID>`. `impl_has_list_links!` and `impl_has_list_links_self_ptr!` generate these helper traits. `impl_list_item!` generates full `ListItem<ID>` implementations for either `ListLinks` or `ListLinksSelfPtr`.

## Control flow
For plain `ListLinks`, the generated `view_links` returns the embedded field address, while `view_value` and `post_remove` use `container_of!` to recover the outer object. For `ListLinksSelfPtr`, `prepare_to_insert` writes the object pointer into the self-pointer storage, and `view_value` reads it back. This supports unsized or trait-object list item types where `container_of!` alone cannot recover metadata.

## Dependencies
The file depends on `crate::list::{ListItem, ListLinks, ListLinksSelfPtr}`, `container_of!`, `Opaque::cast_into`, `offset_of!`, and the macro system used by downstream list item declarations.

## Integration points
`list.rs` re-exports these macros. Driver and subsystem code uses them together with `impl_list_arc_safe!` to make a refcounted type insertable into `List<T, ID>`.

## Risks
The macros reduce but do not eliminate unsafe layout risk. The field path must not follow pointers, and the selected field must be the actual embedded list link for the same `ID`. Several safety comments still have `TODO`, which marks areas where the proof should be tightened even though the code path is intended to be sound.

## Test/build signals
The primary signals are compile-time type checks inside the macros, including `offset_of!` and field type matching. The list doctests in `list.rs` exercise both plain-link and self-pointer macro paths.
