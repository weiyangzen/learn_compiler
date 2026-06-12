# Research: sources/linux/rust/kernel/configfs.rs

## Purpose

This file implements Rust abstractions for configfs, allowing kernel modules to expose userspace-created configuration hierarchies. It supports subsystems, groups, attributes, static item types, and dynamic subgroup creation, while explicitly omitting items, symlinks, disconnect notifications, and default groups.

## Important APIs/data structures

- `Subsystem<Data>` owns a `configfs_subsystem` and pinned root data, and registers/unregisters with configfs.
- `Group<Data>` owns a `config_group` and pinned group data.
- `unsafe trait HasGroup<Data>` maps Rust containers to embedded C `config_group` pointers.
- `GroupOperations` defines dynamic subgroup creation through `make_group` and optional `drop_item`.
- `Attribute<const ID, O, Data>` wraps `configfs_attribute` and dispatches to `AttributeOperations<ID>`.
- `AttributeOperations` defines required `show` and optional `store`.
- `AttributeList<N, Data>` stores a null-terminated static pointer array for C.
- `ItemType<Container, Data>` wraps `config_item_type` and selects group/item operation vtables.
- `configfs_attrs!` declares static attributes, attribute lists, and item types.

## Control flow

`Subsystem::new` zero-initializes the C subsystem, initializes the root group name/type and mutex, initializes pinned data, then calls `configfs_register_subsystem`. Drop unregisters the subsystem and destroys the mutex. `Group::new` initializes a named group with an item type and data.

For `mkdir`, the C `make_group` callback gets parent data, invokes `Parent::make_group`, allocates `Arc<Group<Child>>`, leaks the Arc into raw form, and returns the embedded C group pointer. For removal, `drop_item` finds the Rust child group from the C item, optionally calls the parent hook with an `ArcBorrow`, and drops the C config item reference. The item release callback later reconstructs the `Arc<Group<Data>>` from raw and drops it.

Attribute `show` and `store` callbacks find the containing group/subsystem data, convert the page buffer to Rust slice/array references, call the trait implementation, and translate `Result` into byte counts or negative errno values.

## Dependencies

The file depends on allocation flags, `container_of!`, `PAGE_SIZE`, prelude types, `CString`, `Arc`, `ArcBorrow`, `Opaque`, `UnsafeCell`, `PhantomData`, pin-init macros, C configfs bindings, mutex initialization/destruction, `ThisModule`, `CStr`, and `build_error!`.

## Integration points

The `configfs_attrs!` macro is the main user-facing integration point: it creates static attributes and an `ItemType` that `Subsystem::new` or `Group::new` accepts. Trait vtable detection controls optional `store` and `drop_item` hooks. The sample in the module docs demonstrates embedding `Subsystem<Configuration>` in a module and implementing per-attribute operations on the data type.

## Risks

The code relies heavily on pointer/container conversions between C `config_item`, `config_group`, `configfs_subsystem`, `Subsystem<Data>`, and `Group<Data>`. Arc raw ownership must balance exactly between `make_group`, `drop_item`, and release. Attribute `show` casts the page pointer to `[u8; PAGE_SIZE]`, so the C callback contract must provide at least that much writable memory. The macro uses generated static identifiers based on the data type and attribute names, so naming collisions or complex type paths may need care.

## Test/build signals

No local tests are defined. The module includes a large `ignore` example and macro expansion documentation. Build signals include vtable macro generation, const static construction by `configfs_attrs!`, and C binding compatibility.
