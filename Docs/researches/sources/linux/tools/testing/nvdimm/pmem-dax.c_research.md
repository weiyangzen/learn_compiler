# Research: sources/linux/tools/testing/nvdimm/pmem-dax.c

## Purpose
This file overrides `__pmem_direct_access()` for nfit tests so pmem DAX access works with vmalloc-backed synthetic persistent memory.

## Important APIs/data structures
- `long __pmem_direct_access(struct pmem_device *pmem, pgoff_t pgoff, long nr_pages, enum dax_access_mode mode, void **kaddr, unsigned long *pfn)` is the overridden access helper.
- It uses `pmem->data_offset`, `pmem->phys_addr`, `pmem->virt_addr`, `pmem->size`, `pmem->pfn_pad`, and `pmem->bb`.
- `is_bad_pmem()` checks badblock coverage.
- `get_nfit_res()` detects synthetic nfit resources; `vmalloc_to_page()` and `page_to_pfn()` translate vmalloc-backed memory.

## Control flow
The function computes an offset from `pgoff`, rejects bad pmem ranges with `-EIO`, then checks whether the target address belongs to an nfit test resource. For test resources it returns at most one page, sets `kaddr` to the vmalloc-backed address, and sets `pfn` from the backing page. For normal resources it returns the direct virtual address and physical PFN, with badblock presence limiting the returned range to the requested pages.

## Dependencies
It depends on `test/nfit_test.h`, block/DAX headers, and nvdimm `pmem.h`/`nd.h` internals.

## Integration points
`Kbuild` appends this object to `nd_pmem-y`, replacing or overriding direct-access behavior for the pmem test module. It works with `test/iomap.c` resource lookup to identify fake pmem ranges.

## Risks
The test-resource path deliberately limits DAX to a single page because vmalloc memory is not physically contiguous in the same way real pmem is. Changes to `struct pmem_device`, badblock units, or direct-access return semantics can invalidate the override.

## Test/build signals
Build success confirms the direct-access signature and pmem internals are still compatible. Runtime failures include `-EIO` for badblocks, wrong `kaddr` or PFN translation, and incorrect range length returned to DAX callers.
