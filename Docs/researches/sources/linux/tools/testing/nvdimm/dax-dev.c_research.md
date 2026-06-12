# Research: sources/linux/tools/testing/nvdimm/dax-dev.c

## Purpose
This file overrides DAX device page-offset-to-physical-address translation for nfit tests backed by vmalloc memory.

## Important APIs/data structures
- `phys_addr_t dax_pgoff_to_phys(struct dev_dax *dev_dax, pgoff_t pgoff, unsigned long size)` walks `dev_dax->ranges`.
- It uses `struct dev_dax_range`, `struct range`, `range_len()`, `PHYS_PFN()`, and `PFN_PHYS()`.
- `get_nfit_res(addr)` identifies synthetic nfit test resources.
- For test resources, `vmalloc_to_page()` and `page_to_pfn()` translate the vmalloc-backed address to a real page frame.

## Control flow
The function searches each devdax range for the requested page offset. If the requested span fits, it returns the computed address for normal resources. For nfit test resources, it rejects alignments larger than `PAGE_SIZE`, converts the vmalloc address to a backing page PFN, and returns that physical page address. If no range matches, it returns `-1`.

## Dependencies
It depends on `test/nfit_test.h`, Linux memory headers, and private DAX driver definitions from `drivers/dax/dax-private.h`.

## Integration points
`Kbuild` appends this file to the `device_dax` test module, overriding the production translation helper for test-backed resources.

## Risks
The file includes a private driver header, so it is sensitive to internal DAX structure changes. The vmalloc special case only supports `PAGE_SIZE` alignment; larger alignments deliberately fail for test resources.

## Test/build signals
Build success confirms private DAX structures still match. Runtime failures appear as `-1` translations or incorrect PFNs for nfit test resources.
