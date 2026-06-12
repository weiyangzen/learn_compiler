# Research: sources/linux/drivers/iommu/iommufd/iova_bitmap.c

## Purpose

`iova_bitmap.c` implements an exported helper for iterating and updating a userspace bitmap that represents an IOVA range. It is designed for dirty-page reporting and similar flows where kernel code receives IOVA ranges from an IOMMU/domain layer and sets corresponding bits in a user-provided bitmap.

## Important APIs/Data Structures

- `struct iova_bitmap` tracks the whole IOVA range, userspace bitmap pointer, current mapped window, current u64 index, and total number of u64 indices.
- `struct iova_bitmap_map` describes the currently pinned user pages backing a window of bitmap memory: base IOVA, length, bit granularity shift, page offset, number of pinned pages, and `struct page **`.
- `iova_bitmap_alloc()` initializes the object, computes `mapped_total_index`, allocates one page for the page pointer array, and stores the base IOVA/length/page-size granularity.
- `iova_bitmap_free()` unpins any mapped window, frees the page pointer array, and frees the object.
- `iova_bitmap_for_each()` invokes the caller callback for the full IOVA range.
- `iova_bitmap_set()` pins/advances windows as needed and sets bits covering an absolute IOVA subrange in the user bitmap.

## Control Flow

Allocation records the full range but does not pin bitmap pages immediately. When `iova_bitmap_set()` sees that the requested range is not inside the current mapped window, it calls `iova_bitmap_advance_to()`, which unpins the previous window, computes the new bitmap index from IOVA offset, and calls `iova_bitmap_get()` to pin a bounded number of user pages with `pin_user_pages_fast(FOLL_WRITE)`.

`iova_bitmap_set()` then converts the IOVA range to bit offsets, maps each user page with `kmap_local_page()`, calls `bitmap_set()`, and advances across page boundaries. If the range extends beyond the pinned window, it loops through `update_indexes` to pin the next window and continue.

## Dependencies

The file depends on highmem mapping helpers, user page pinning, bitmap operations, slab allocation, and the public `linux/iova_bitmap.h` type/callback definitions. It exports its public functions in the `IOMMUFD` namespace.

## Integration Points

The helper is used by iommufd dirty tracking paths, where domain code reports dirty IOVAs and the bitmap helper translates those reports into the userspace bitmap buffer. `iommufd_private.h` includes `linux/iova_bitmap.h` so other iommufd modules can use the type.

## Risks

The main risks are off-by-one range calculations, overflow around `iova + length - 1`, stale page pins if an error path fails to unpin, and incorrect bit addressing when the userspace bitmap pointer is not page-aligned. `iova_bitmap_set()` silently returns if advancing/pinning fails, so callers must obtain error signaling through the surrounding iteration/reporting API rather than expecting per-set errors.

## Test/Build Signals

Build coverage requires the exported symbol declarations to match `linux/iova_bitmap.h`. Runtime signals come from iommufd dirty bitmap tests that allocate a bitmap, set dirty regions, and verify the resulting user bitmap. Fault-injection or invalid user buffers should exercise pin failure and cleanup behavior.
