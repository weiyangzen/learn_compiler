# Research: sources/linux/drivers/media/common/videobuf2/frame_vector.c

## Purpose

This file implements frame-vector helpers used by Videobuf2 memory handling. A `struct frame_vector` stores either pinned `struct page *` pointers or page frame numbers for a userspace virtual address range. The helpers allocate and destroy vectors, pin user pages, release pins, and convert the stored representation between pages and PFNs.

## Important APIs and Data Structures

- `get_vaddr_frames(start, nr_frames, write, vec)`: pins up to `nr_frames` pages starting at a user virtual address and records them in `vec`.
- `put_vaddr_frames(vec)`: unpins pages previously acquired by `get_vaddr_frames()` and invalidates the vector.
- `frame_vector_to_pages(vec)`: converts stored PFNs to `struct page *` pointers when all PFNs are valid.
- `frame_vector_to_pfns(vec)`: converts stored pages to PFNs.
- `frame_vector_create(nr_frames)`: allocates a `struct frame_vector` sized for the requested number of frame slots.
- `frame_vector_destroy(vec)`: frees a vector and asserts that no frames remain recorded.
- `struct frame_vector`: defined in `<media/frame_vector.h>` and used here through fields such as `nr_allocated`, `nr_frames`, `got_ref`, `is_pfns`, and flexible array `ptrs`.

## Control Flow

`frame_vector_create()` validates a nonzero, reasonably bounded frame count, allocates enough memory with `kvmalloc()`, stores the capacity, and initializes the active frame count to zero. Callers then pass the vector to `get_vaddr_frames()`.

`get_vaddr_frames()` clamps requests to the allocated capacity, strips pointer tags with `untagged_addr()`, builds `FOLL_LONGTERM` and optional `FOLL_WRITE` flags, and calls `pin_user_pages_fast()`. On success it marks the vector as holding referenced page pointers, records the number pinned, and returns that count. If no page was pinned, it clears `nr_frames` and returns the original error or `-EFAULT`.

`put_vaddr_frames()` only releases references when `got_ref` is set. It asks `frame_vector_pages()` for page pointers, warns if that conversion fails, then calls `unpin_user_pages()` and resets `got_ref` and `nr_frames`.

The conversion helpers reinterpret the same storage array. `frame_vector_to_pfns()` walks page pointers and writes PFN values back into the array. `frame_vector_to_pages()` validates PFNs with `pfn_valid()`, converts each PFN to a page pointer, and flips `is_pfns` back to false.

`frame_vector_destroy()` asserts that callers already released active frames, then frees the allocation with `kvfree()`.

## Dependencies

- Includes Linux memory-management headers such as `<linux/mm.h>`, `<linux/pagemap.h>`, `<linux/vmalloc.h>`, `<linux/slab.h>`, and scheduler/error/kernel headers.
- Uses `pin_user_pages_fast()` and `unpin_user_pages()` for long-term user page pins.
- Uses `untagged_addr()` for architectures with tagged user pointers.
- Uses `pfn_valid()`, `pfn_to_page()`, and `page_to_pfn()` for representation conversion.
- Depends on `<media/frame_vector.h>` for the struct and helper accessors `frame_vector_pages()` and `frame_vector_pfns()`.

## Integration Points

- Built into `videobuf2-common.o` whenever `CONFIG_VIDEOBUF2_CORE` is enabled by the local Makefile.
- Exported symbols are available to other kernel components that use frame vectors for media buffer memory handling.
- Videobuf2 memory backends can use these helpers to translate userspace ranges into pinned pages or PFNs before mapping or DMA setup.
- The implementation no longer follows `VM_IO` mappings and relies on page pinning rather than non-refcounted PFNs for normal user memory.

## Risks

- Long-term page pins can interfere with migration, reclaim, and filesystem writeback if callers hold them too long.
- `get_vaddr_frames()` can return fewer frames than requested; callers must handle partial success.
- Conversion between pages and PFNs reuses the same storage and changes `is_pfns`; callers must respect the current representation before dereferencing entries.
- `frame_vector_to_pages()` does not acquire page references for PFN-derived pages, so lifetime ownership remains with the caller's mapping assumptions.
- `frame_vector_destroy()` uses `VM_BUG_ON(vec->nr_frames > 0)`, so missing `put_vaddr_frames()` can become a debug-time failure.
- The allocation size uses `struct_size()` and a defensive upper bound; callers should still avoid unreasonably large frame vectors.

## Test and Build Signals

- Build signal is successful compilation into `videobuf2-common.o` under `CONFIG_VIDEOBUF2_CORE`.
- Functional tests should cover zero-frame requests, capacity clamping, read and write pinning, partial pin failures, and release through `put_vaddr_frames()`.
- Conversion tests should cover pages to PFNs, valid PFNs to pages, invalid PFN rejection, and no-op conversions when already in the target representation.
- Memory-debug signals include no leaked page pins after userspace buffer teardown and no `VM_BUG_ON` in `frame_vector_destroy()`.
