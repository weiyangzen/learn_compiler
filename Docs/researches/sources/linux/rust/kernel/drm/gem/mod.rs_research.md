# Research: sources/linux/rust/kernel/drm/gem/mod.rs

## Purpose

This file implements the base Rust DRM GEM abstraction. It defines driver object hooks, typed GEM object wrappers, GEM refcount integration, handle/mmap helpers, and the DRM file operations used by GEM drivers.

## Important APIs/data structures

- `impl_aref_for_gem_obj!` implements `AlwaysRefCounted` using `drm_gem_object_get/put`.
- `DriverObject` is the driver-side trait for object data creation plus optional handle open/close callbacks.
- `IntoGEMObject` converts between typed Rust objects and raw `struct drm_gem_object`.
- `BaseObject` provides `size`, `create_handle`, `lookup_handle`, and `create_mmap_offset`.
- `BaseObjectPrivate` exposes the object's `dma_resv` pointer to shmem helpers.
- `Object<T>` embeds a `drm_gem_object` and pinned driver object data `T`.
- `OBJECT_FUNCS` defines free/open/close callbacks for base GEM objects.
- `create_fops` returns the DRM/GEM `file_operations` table.

## Control flow

`Object::new` pin-allocates the wrapper, initializes driver object data with `T::new`, installs object funcs, and calls `drm_gem_object_init`. If initialization fails after private GEM setup, it calls `drm_gem_private_object_fini`. On success, it leaks the `KBox` into an `ARef<Self>` that owns the initial GEM reference.

GEM open/close callbacks recover the typed file and typed object, then call `T::open` or `T::close`. The free callback releases the C GEM object and reconstructs the `KBox` for Rust drop. Handle helpers call DRM core functions and convert looked-up raw objects back into typed `ARef<Self>`.

## Dependencies

The file depends on DRM driver/file/device modules, `bindings` GEM functions, `ARef`, `AlwaysRefCounted`, `Opaque`, `KBox`, `Pin`, `to_result`, and optional `shmem` when `CONFIG_RUST_DRM_GEM_SHMEM_HELPER` is enabled.

## Integration points

`drm/device.rs` includes object allocation callbacks from the selected `Driver::Object`. Driver IOCTL handlers typically use `BaseObject::create_handle`, `lookup_handle`, and `create_mmap_offset`. `drm/gem/shmem.rs` builds a memory-manager-specific object type that also implements `IntoGEMObject` and `AllocImpl`.

## Risks

Typed recovery from raw GEM pointers relies on each callback being installed only for objects of the matching wrapper type. Object lifetime spans C refcounts and Rust ownership, so the free callback must be the only place that reconstructs the box. `lookup_handle` assumes a DRM driver has a single file implementation and that the looked-up handle belongs to the same driver object type. The `create_fops` table must match DRM core expectations for GEM mmap/ioctl paths.

## Test/build signals

Signals include object creation success/failure cleanup, handle creation and lookup, object open/close callbacks, mmap offset creation, refcount get/put through `ARef`, and file operations invoking DRM core open/release/ioctl/mmap paths. Optional builds should cover both with and without shmem helper support.
