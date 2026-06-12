# Research: sources/linux/rust/kernel/drm/driver.rs

## Purpose

This file defines the Rust DRM driver trait, driver metadata, memory-allocation operation hooks, and the registration wrapper that registers/unregisters a DRM device with userspace.

## Important APIs/data structures

- `FEAT_GEM` selects the DRM GEM driver feature.
- `DriverInfo` stores major/minor/patchlevel, name, and description for `struct drm_driver`.
- `AllocOps` contains optional C callback slots for GEM object creation, PRIME import/export, and dumb-buffer operations.
- `AllocImpl` is an internal trait implemented by GEM memory managers to provide allocation callbacks for a specific `drm::Driver`.
- `#[vtable] trait Driver` defines associated `Data`, `Object`, `File`, static `INFO`, and static `IOCTLS`.
- `Registration<T>` owns an `ARef<drm::Device<T>>` and unregisters it on drop.

## Control flow

`drm::Device<T>` consumes `Driver` metadata and allocation ops to build the actual `drm_driver` vtable. `Registration::new` calls `drm_dev_register` on the raw DRM device and stores an owning reference. `Registration::new_foreign_owned` first verifies that the DRM device's embedded base device matches the provided bound device, registers the DRM device, and then hands the registration to `devres::register` so unbind unregisters it automatically.

Dropping `Registration<T>` calls `drm_dev_unregister`, relying on the stored `ARef` to keep the DRM device alive while registered.

## Dependencies

The file depends on DRM device/GEM/file/ioctl modules, `device::Device<Bound>`, `devres`, `ARef`, `bindings::drm_dev_register`, and `bindings::drm_dev_unregister`.

## Integration points

Driver implementations fill in this trait. `drm/device.rs` reads `INFO`, `IOCTLS`, `Object::ALLOC_OPS`, and `File` callbacks. `drm/gem` and `drm/gem/shmem` implement `AllocImpl`. `devres.rs` is used to tie DRM registration to the parent device lifecycle.

## Risks

`new_foreign_owned` must only accept a `Device<Bound>` that is the same underlying device as the DRM device; it checks raw pointer equality and returns `EINVAL` otherwise. Registration ownership is intentionally moved into devres, so resource lifetime depends on devres executing the drop callback. Allocation ops are raw C function pointers, making type consistency between `Driver`, `Object`, and `File` important.

## Test/build signals

Signals include successful `drm_dev_register`, automatic `drm_dev_unregister` through drop/devres, mismatch rejection in `new_foreign_owned`, driver metadata appearing in the vtable, and IOCTL/GEM callback arrays matching the selected driver types.
