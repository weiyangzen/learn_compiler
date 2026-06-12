# Research: sources/linux/rust/kernel/drm/device.rs

## Purpose

This file implements the typed Rust wrapper for DRM devices. It allocates `struct drm_device` instances with embedded Rust driver data, builds the corresponding `drm_driver` vtable, handles release/refcounting, and connects DRM devices to workqueue traits.

## Important APIs/data structures

- `Device<T: drm::Driver>` is a `repr(C)` struct containing an opaque `bindings::drm_device` and `T::Data`.
- `VTABLE` is a `bindings::drm_driver` assembled from `T::INFO`, `T::IOCTLS`, file callbacks, GEM allocation ops, and GEM file operations.
- `GEM_FOPS` is the DRM file-operations table created by `drm::gem::create_fops`.
- `Device::new` allocates the DRM device, initializes Rust driver data, installs the final vtable, and returns `ARef<Self>`.
- `from_raw`, `from_drm_device`, and `into_drm_device` convert between raw DRM pointers and the typed wrapper.
- `AlwaysRefCounted`, `AsRef<device::Device>`, `HasWork`, and `HasDelayedWork` implementations integrate with core abstractions.

## Control flow

`Device::new` computes a kmalloc-compatible layout for the Rust wrapper and calls `__drm_dev_alloc` with the offset of the embedded `drm_device`. It uses a temporary vtable without a release callback until `T::Data` is pinned and initialized, so allocation cleanup cannot drop uninitialized data. After data init, it installs the final static vtable and transfers the initial DRM refcount into `ARef<Self>`.

When the DRM core releases the device, the `release` callback converts the raw `drm_device` pointer back to `Self` and drops the whole wrapper. Refcount operations call `drm_dev_get` and `drm_dev_put`.

## Dependencies

The file depends on `bindings` DRM APIs, `device::Device`, DRM driver/file/GEM modules, `Kmalloc`, `ARef`, `Opaque`, `WorkItem`, `HasWork`, `HasDelayedWork`, and C configuration for legacy DRM fields.

## Integration points

`drm::driver::Registration` registers instances of this device with userspace. `drm::file` callbacks are installed into the vtable. GEM allocation hooks come from the driver's selected object type. Workqueue integration lets driver data stored inside `Device<T>` own work items whose pointer type is `ARef<Device<T>>`.

## Risks

The layout offset passed to `__drm_dev_alloc` and container conversions must remain exact. The temporary vtable is important for init-failure safety. The static vtable binds many generic associated types, so a mismatch between `T::Object`, `T::File`, and `T::IOCTLS` would surface as incorrect callbacks. `from_raw` is public hidden for macros and relies on callers ensuring the raw device belongs to the expected driver type.

## Test/build signals

Signals include creating a DRM device, failing `T::Data` initialization without double-drop, registering/unregistering, open/postclose callbacks through the vtable, GEM object hooks, legacy and non-legacy DRM builds, and workqueue callbacks resolving back to embedded driver data.
