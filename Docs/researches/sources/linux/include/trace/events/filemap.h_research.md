# Research: sources/linux/include/trace/events/filemap.h

## Purpose
This header defines `filemap` tracepoints for page-cache insertion/removal, filemap page range access, faults, and writeback error sequencing. It focuses on mapping host identity, folio/page offsets, PFNs, folio order, and errseq values.

## Important APIs/data structures
The trace contracts use `struct folio`, `struct address_space`, `struct file`, `pgoff_t`, and `errseq_t`. Event classes define page-cache single-folio events (`mm_filemap_delete_from_page_cache`, `mm_filemap_add_to_page_cache`) and range events (`mm_filemap_get_pages`, `mm_filemap_map_pages`). Standalone events are `mm_filemap_fault`, `filemap_set_wb_err`, and `file_check_and_advance_wb_err`.

## Control flow
The single-folio event class records PFN, inode number, folio index, backing device, and folio order. Range events record mapping host inode/device and convert start/end page indexes to byte offsets in the print format. Fault tracing records one mapping index. Writeback error events record errseq changes on the mapping or file, including old and new values for `file_check_and_advance_wb_err`.

## Dependencies
The header includes `<linux/types.h>`, `<linux/tracepoint.h>`, `<linux/mm.h>`, `<linux/memcontrol.h>`, `<linux/device.h>`, `<linux/kdev_t.h>`, and `<linux/errseq.h>`. It depends on folio helpers (`folio_pfn()`, `folio_order()`), address-space host fields, `PAGE_SHIFT`, and device major/minor macros.

## Integration points
The events integrate with mm/filemap page-cache operations, page fault handling, and writeback error propagation. They help diagnose cache churn, readahead/page lookup ranges, mapping faults, and delayed writeback error reporting to files.

## Risks
The header assumes mappings have valid host inodes; it handles block-device style hosts by using `i_rdev` when `i_sb` is absent. Page-cache events can be extremely high volume. PFN and inode/device output can be sensitive in traces.

## Test/build signals
Compilation validates folio, mapping, and errseq field access. Runtime signals include enabling `filemap:*` while creating, reading, mapping, faulting, truncating, and writing files, plus forcing writeback errors when possible to confirm errseq events.
