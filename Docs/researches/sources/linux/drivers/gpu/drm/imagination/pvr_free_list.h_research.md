# Research: sources/linux/drivers/gpu/drm/imagination/pvr_free_list.h

## Purpose
`pvr_free_list.h` declares the kernel-facing free-list model used by the Imagination DRM driver. It exposes lookup, lifetime, HWRT attachment, creation/destruction, and firmware request handlers for PM free lists.

## Important APIs/data structures
The header defines `struct pvr_free_list_node` for one allocated memory block and `struct pvr_free_list` for the full free-list object. Important fields include `ref_count`, backing GEM object `obj`, firmware object `fw_obj`, firmware ID `fw_id`, page accounting fields, `mem_block_list`, `hwrt_list`, and the protected GPU address supplied by userspace. Inline APIs provide refcounted lookup from per-file handles and device-wide firmware IDs.

## Control flow
Callers create a free list with `pvr_free_list_create()`, publish it through a per-file handle table outside this header, look it up with `pvr_free_list_lookup()` for userspace handles or `pvr_free_list_lookup_id()` for firmware IDs, and release references with `pvr_free_list_put()`. Firmware FWCCB handlers route grow and reconstruction requests to the exported processing functions.

## Dependencies
The header includes Linux kref, list, mutex, xarray, and UAPI free-list argument definitions. It depends on `pvr_device.h` for device/file types and forward-declares firmware object, GEM object, and HWRT data structures to avoid heavier includes.

## Integration points
`pvr_hwrt` stores free-list pointers and links HWRT data into `hwrt_list`. Job and firmware recovery code observe HWRT state indirectly through reconstruction handling. Per-file cleanup calls `pvr_destroy_free_lists_for_file()` to erase all free-list handles and drop initial references.

## Risks
The inline firmware-ID lookup uses `kref_get_unless_zero()` because release erases IDs after refcount reaches zero; callers must preserve that pattern for asynchronous FWCCB paths. Any direct field access below `lock` must hold `free_list->lock`. The comment in `pvr_free_list_lookup_id()` mentions contexts, but the logic applies to free lists; future maintainers should avoid copying that stale wording into behavioral assumptions.

## Test/build signals
Header build coverage validates type visibility, inline lookup compilation, and firmware command type declarations. Runtime indicators include correct refcount behavior during file close, FWCCB grow/reconstruct requests not racing object destruction, and no `WARN_ON(!list_empty(&free_list->hwrt_list))` during release.
