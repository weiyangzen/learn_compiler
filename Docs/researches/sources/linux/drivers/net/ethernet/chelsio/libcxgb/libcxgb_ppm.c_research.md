# Research: sources/linux/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.c

## Purpose
This file implements the Chelsio iSCSI Direct Data Placement PagePod Manager. It allocates and releases pagepod entries, creates DDP tags, builds pagepod headers, manages per-CPU and global pagepod bitmaps, and initializes/refcounts the shared manager.

## Important APIs/Data Structures
- `cxgbi_ppm_init()` creates or references a `struct cxgbi_ppm`.
- `cxgbi_ppm_ppods_reserve()` reserves pagepod entries and returns a hardware index and DDP tag.
- `cxgbi_ppm_ppod_release()` frees a previously reserved pagepod range.
- `cxgbi_ppm_make_ppod_hdr()` fills a hardware pagepod header.
- `cxgbi_tagmask_set()` derives a tag mask from pagepod capacity.
- Internal helpers manage per-CPU pools, global bitmap allocation, color increments, wraparound, and EDRAM/DDR region boundaries.

## Control Flow
Initialization validates contiguous EDRAM/DDR regions, computes total pagepod capacity, optionally reserves per-CPU pools, allocates one `vzalloc()` block for the manager, metadata, and bitmap, initializes locks/refcount, copies tag format, sets base index, and publishes the pointer after a second race check. Reservation tries the current CPU pool first, then the global pool, marks entries, increments color, and constructs a DDP tag. Release finds the stored pod count and clears the appropriate per-CPU or global bitmap.

## Dependencies
The file depends on Linux bitmap, percpu allocation, kref, PCI/netdevice, scatterlist-related types, and `libcxgb_ppm.h` tag/pagepod definitions.

## Integration Points
The exported `cxgbi_*` symbols are consumed by Chelsio storage offload code that needs to map host pages into adapter pagepod memory and encode/decode DDP tags.

## Risks
Bitmap bounds and pool partitioning are critical. Incorrect `npods`, `pool_rsvd`, or base-index math can allocate overlapping hardware pagepods. `cxgbi_ppm_init()` has a race-aware double check, but concurrent initialization still depends on callers sharing `ppm_pp` correctly. Release relies on `ppod_data[idx].npods` being valid and does not clear it after unmarking.

## Test/Build Signals
Tests should cover initialization with and without EDRAM, repeated init/refcount release, per-CPU pool fallback to global pool, reservation/release wraparound, tag color changes, invalid release indexes, and default page-size lookup.
