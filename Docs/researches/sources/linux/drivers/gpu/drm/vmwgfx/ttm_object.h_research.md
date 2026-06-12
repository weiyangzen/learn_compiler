# Research: sources/linux/drivers/gpu/drm/vmwgfx/ttm_object.h

## Purpose
`ttm_object.h` declares the vmwgfx TTM object abstraction used for user-visible resource handles, per-file references, and PRIME-aware dma-buf objects. It is the public contract consumed by vmwgfx resource implementations.

## Important APIs/Data Structures
- `enum ttm_object_type` reserves core types and driver-specific type slots.
- `struct ttm_base_object` carries the object file owner, kref, handle, type, shareability flag, and release callback.
- `struct ttm_prime_object` embeds a base object and adds a dma-buf mutex, size, real type, cached dma-buf pointer, and wrapped release callback.
- Public APIs include base-object init/lookup/unref, ref-object add/unref, object file/device init/release, and PRIME fd/handle conversion.
- `ttm_base_object_type()` hides the `ttm_prime_type` wrapper by returning the underlying real type for prime objects.
- `ttm_base_object_kfree()` and `ttm_prime_object_kfree()` encode the expected RCU-free pattern for derived objects.

## Control Flow
Callers create a `ttm_object_device` at device initialization, a `ttm_object_file` at DRM file open, then initialize embedded base or prime objects during resource creation. User destroy paths typically call `ttm_ref_object_base_unref()`, file close calls `ttm_object_file_release()`, and final base kref release invokes the resource-specific `refcount_release` callback.

## Dependencies
The header depends on Linux dma-buf, kref, list, RCU, and DRM TTM buffer object declarations. It forward-declares `ttm_object_file` and `ttm_object_device`, keeping their internal layout private to `ttm_object.c`.

## Integration Points
User resource code embeds `ttm_base_object` in structures such as contexts and passes `VMW_RES_*`-style driver object types through this API. PRIME-capable resources embed `ttm_prime_object` so GEM/dma-buf fd interop can reuse the handle manager.

## Risks
The header documents that a base-object reference should only be held by a ref object, so direct kref ownership outside the API can break release assumptions. The release callback takes a pointer-to-pointer and is expected to clear it; implementations that forget this can leave stale pointers. The inline `ttm_bo_wait()` wrapper depends on the layout of `struct ttm_operation_ctx` initializer fields matching the two booleans.

## Test/Build Signals
Build signals include compile-time type checking of callback signatures and availability of TTM and dma-buf headers. Functional tests should exercise file-close cleanup, duplicate reference adds, non-shareable lookup failures, and PRIME handle/fd round trips.
