# Research: sources/linux/drivers/iommu/iommufd/ioas.c

## Purpose

`ioas.c` implements the user-visible IO Address Space (IOAS) ioctl operations for iommufd. It creates and destroys `IOMMUFD_OBJ_IOAS` objects, exposes allowed IOVA ranges, maps user memory or file-backed memory into an IOAS, copies mappings between IOAS objects, unmaps mappings, changes the owning process for file-backed mappings, and handles IOAS-specific options.

## Important APIs/Data Structures

- `struct iommufd_ioas` is allocated by `iommufd_ioas_alloc()` and owns an `io_pagetable`, a mutex, and a list of associated paging HWPTs.
- `iommufd_ioas_alloc_ioctl()` services `IOMMU_IOAS_ALLOC`, returns `out_ioas_id`, and finalizes the object under `iommufd_ctx::ioas_creation_lock`.
- `iommufd_ioas_iova_ranges()` walks `ioas->iopt.reserved_itree` holes and returns allowed ranges plus `out_iova_alignment`.
- `iommufd_ioas_allow_iovas()` loads user-provided `struct iommu_iova_range` entries into a temporary interval tree and atomically swaps the IOAS allowed IOVA tree through `iopt_set_allow_iova()`.
- `iommufd_ioas_map()` and `iommufd_ioas_map_file()` convert UAPI map flags to `IOMMU_READ`, `IOMMU_WRITE`, and `IOMMU_CACHE`, then call `iopt_map_user_pages()` or `iopt_map_file_pages()`.
- `iommufd_ioas_copy()` obtains a `pages_list` from the source IOAS with `iopt_get_pages()` and installs it in the destination with `iopt_map_pages()`.
- `iommufd_ioas_unmap()` handles either full IOAS teardown (`iova == 0 && length == U64_MAX`) or a range unmap.
- `iommufd_ioas_change_process()` coordinates all IOAS objects in a context to transfer pin accounting/source ownership for file-backed mappings.
- `iommufd_option_rlimit_mode()` and `iommufd_ioas_option()` implement context rlimit mode and IOAS huge-page option handling.

## Control Flow

Creation reserves an object ID, initializes `io_pagetable`, responds to userspace, and only then finalizes the object so other threads can see it. Mapping validates flags and overflow, resolves the target IOAS, selects fixed-vs-allocated IOVA behavior, then delegates page pinning and domain population to the `io_pagetable` layer. Copying first resolves the source pages, then maps the same backing pages into the destination and frees the temporary pages list regardless of destination outcome. Unmap calls into `iopt_unmap_all()` or `iopt_unmap_iova()` and reports the actual unmapped length.

`iommufd_ioas_change_process()` is the broadest path: it takes the write side of every IOAS `iova_rwsem` in ID order while holding `ioas_creation_lock`, verifies all areas are file-backed, computes pin charges that need to move to `current`, charges the new owner, uncharges old owners, then swaps each `iopt_pages` source `mm`, task, and user.

## Dependencies

This file depends on `io_pagetable` primitives for IOVA validation, page mapping, unmapping, allowed/reserved ranges, and huge-page toggling. It uses iommufd object lifetime helpers from `main.c`/`iommufd_private.h`, interval tree span iteration, xarrays, Linux IOMMU protection flags, capability checks, and UAPI structures from `linux/iommufd.h`.

## Integration Points

The ioctl dispatch table in `main.c` routes IOAS commands here. VFIO compatibility code uses `iommufd_ioas_alloc()` and `iopt_*` mapping helpers for legacy container behavior. Hardware page tables and devices attach to the `io_pagetable` stored in each IOAS. Selftest code can alter IOAS reserved ranges and uses the syzkaller IOVA conversion hook called from `iommufd_ioas_copy()`.

## Risks

The main risks are lifetime and locking bugs around object finalization, nested `iova_rwsem` acquisition during process changes, and incorrect pin-accounting transfer when a mapping is shared across IOAS copies. Map/unmap paths also guard against overflow and unsupported flags; missing those checks could expose invalid IOVA ranges or cache-coherency assumptions. The allowed IOVA swap must remain atomic, because partially installed allowed ranges would change allocation semantics mid-call.

## Test/Build Signals

Build coverage requires `CONFIG_IOMMUFD`; VFIO-compatible behavior additionally depends on `CONFIG_IOMMUFD_VFIO_CONTAINER`. Runtime validation comes from iommufd selftests that allocate IOAS objects, add reserved ranges, map/copy/unmap memory, toggle huge-page options, exercise dirty tracking through HWPTs, and use fault-injection via `iommufd_should_fail()`.
