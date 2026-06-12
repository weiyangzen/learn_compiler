# Research: sources/linux/drivers/gpu/drm/vmwgfx/ttm_object.c

## Purpose
`ttm_object.c` implements vmwgfx's local TTM-style user object and reference-object manager. It gives user-visible driver resources stable per-device handles, per-file references that are automatically dropped on file close, shareability checks, and PRIME dma-buf export/import-by-fd support for objects represented by `struct ttm_prime_object`.

## Important APIs/Data Structures
- `struct ttm_object_file` stores one DRM file's reference list and reference hash, protected by `tfile->lock`.
- `struct ttm_object_device` owns the global object IDR, the wrapped dma-buf ops, and `object_lock`.
- `struct ttm_ref_object` is a per-file reference to a `ttm_base_object`; its hash key is the base object's handle.
- `ttm_base_object_init()`, `ttm_base_object_lookup()`, `ttm_base_object_lookup_for_ref()`, and `ttm_base_object_unref()` are the base-object lifecycle API.
- `ttm_ref_object_add()` and `ttm_ref_object_base_unref()` manage per-file references.
- `ttm_object_file_init()/release()` and `ttm_object_device_init()/release()` allocate and tear down file/device managers.
- `ttm_prime_object_init()`, `ttm_prime_handle_to_fd()`, and `ttm_prime_fd_to_handle()` add dma-buf export support.

## Control Flow
Object creation initializes `base`, allocates a handle from the device IDR, adds an owning reference object to the creating `tfile`, then drops the initial internal base reference so lifetime is held by ref objects and later dma-buf exports. Lookup from an owning file searches the per-file hash under the file spinlock; lookup for new references searches the device IDR under RCU. Reference release removes a `ttm_ref_object` from both hash and list, drops its base-object kref, and frees via RCU. File release repeatedly removes every ref object until the per-file list is empty. PRIME export looks up a shareable prime base object, reuses or creates a dma-buf under `prime->mutex`, and gives the dma-buf its own base reference until `ttm_prime_dmabuf_release()`.

## Dependencies
This file depends on Linux IDR, kref, RCU hash iteration, dma-buf, `file_ref_get()`, and vmwgfx helpers such as `kmalloc_obj`, `vmwgfx_hash_item`, `VMWGFX_NUM_MOB`, and `vmwgfx_drv.h`. It includes `ttm_object.h` for public declarations and wraps driver-provided `dma_buf_ops`.

## Integration Points
Context and other user resources embed `ttm_base_object` or `ttm_prime_object` and call these helpers from define/destroy ioctls. DRM file-private state stores a `ttm_object_file`, so close cleanup funnels through `ttm_object_file_release()`. PRIME fd conversion bridges vmwgfx handles with dma-buf file descriptors while preserving per-file access accounting.

## Risks
The lifetime model relies on callers freeing derived objects with RCU-safe destruction because `ttm_release_base()` removes the IDR entry without `synchronize_rcu()`. `ttm_ref_object_add()` has a race-prone create path: it searches under RCU, allocates outside the lock, and then inserts without rechecking under the spinlock. Any caller exposing non-shareable objects across files should expect `-EPERM`. PRIME release assumes the dma-buf private pointer is still the prime object and that the wrapped release hook does not invalidate it prematurely.

## Test/Build Signals
The file uses `MODULE_IMPORT_NS("DMA_BUF")`, `WARN_ON_ONCE`, `BUG_ON`, and RCU hash APIs, so build coverage needs kernel config support for dma-buf and hashtable helpers. Runtime signals include `-EPERM`, `-EINVAL`, `-ENOENT`, `-ENOSYS`, `-ENOMEM`, and `-ERESTARTSYS` paths. Static review should verify object IDR emptiness warnings at device release and correct file-close cleanup behavior.
