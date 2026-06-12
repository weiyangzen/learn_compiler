# Research: sources/linux/drivers/xen/biomerge.c

## Purpose
`biomerge.c` provides a Xen-aware block I/O merge predicate. It checks whether a bio segment ending in one page can be physically contiguous with another page in Xen's backing frame numbering.

## Important APIs/data structures
The only function is `xen_biovec_phys_mergeable(const struct bio_vec *vec1, const struct page *page)`. It compares `pfn_to_bfn(page_to_pfn(...))` values when Xen and Linux page sizes match.

## Control flow
If `XEN_PAGE_SIZE == PAGE_SIZE`, it computes the backend frame number of the first bio_vec page, adds the number of pages covered by offset plus length, and compares that to the backend frame number of the candidate page. If page sizes differ, it returns false.

## Dependencies
The file depends on block `bio_vec`, page-to-PFN helpers, Xen page/frame translation helpers, and `XEN_PAGE_SIZE`/`PAGE_SIZE`.

## Integration points
Block drivers or queue logic can use this exported predicate to avoid merging bio vectors that are contiguous in Linux PFNs but not contiguous in Xen machine/backend frames.

## Risks
When Xen and Linux page sizes differ, all merges are rejected, which is safe but may reduce I/O performance. The function assumes `vec1->bv_offset + bv_len` page rounding matches merge boundary requirements. Wrong BFN translation would cause invalid merged I/O requests.

## Test/build signals
Build requires `CONFIG_BLOCK` and Xen. Tests should compare merge decisions for contiguous and non-contiguous BFNs, non-zero offsets/lengths, and page-size mismatch configurations.
