# Research: sources/linux/rust/kernel/drm/gem/shmem.rs

## Purpose

This file implements a shmem-backed DRM GEM object wrapper using the DRM GEM shmem helper. It adds shmem-specific object initialization, vtable callbacks, parent reservation reuse, and dumb-buffer/PRIME helper integration.

## Important APIs/data structures

- `ObjectConfig<'a, T>` controls initial shmem object options: `map_wc` and optional `parent_resv_obj`.
- `Object<T>` embeds `bindings::drm_gem_shmem_object`, optional parent reservation owner, and pinned driver object data.
- `VTABLE` provides shmem object callbacks for free, open, close, print info, pin/unpin, sg-table, vmap/vunmap, mmap, and VM ops.
- `Object::new` creates and initializes a shmem-backed GEM object.
- `IntoGEMObject` and `AllocImpl` integrate the shmem object with generic DRM driver machinery.

## Control flow

Creation pin-allocates the wrapper, optionally clones a parent object reference to keep a shared reservation object alive, initializes driver object data, installs the shmem object vtable, and calls `drm_gem_shmem_init`. After taking over the initial refcount as `ARef<Self>`, it applies config: replacing `base.resv` with the parent's reservation pointer if requested and setting the write-combine map flag.

On free, the callback converts the raw GEM base object to `drm_gem_shmem_object`, calls `drm_gem_shmem_release`, then reconstructs the containing Rust `KBox<Self>` for drop.

## Dependencies

The file depends on DRM device/driver/gem modules, `bindings` shmem helper functions, `ARef`, `Opaque`, `KBox`, `Pin`, `container_of!`, and the private `Sealed` trait.

## Integration points

Drivers can choose `drm::gem::shmem::Object<T>` as their `Driver::Object`. `drm/device.rs` pulls `AllocImpl::ALLOC_OPS` into the DRM driver vtable. Generic GEM open/close callbacks from `gem/mod.rs` are reused. Parent reservation reuse depends on `BaseObjectPrivate::raw_dma_resv`.

## Risks

The TODO notes manual DMA reservation lock handling elsewhere in this area, signaling future ww-mutex integration needs. Sharing a parent's `dma_resv` requires holding an owned reference to the parent object; dropping that reference too early would leave a dangling reservation pointer. Raw pointer recovery in free/from_raw depends on the object really being a shmem-backed wrapper of this type. Config fields are only safe to mutate before the object is exposed.

## Test/build signals

Signals include shmem object creation, free callback cleanup, `map_wc` behavior, parent reservation sharing, dumb-create integration, PRIME sg-table import, mmap/vmap paths, and builds gated by `CONFIG_RUST_DRM_GEM_SHMEM_HELPER`.
