# Research: sources/linux/drivers/iommu/io-pgtable.c

## Purpose
Provides the generic io-pgtable allocator dispatch layer that selects a page-table backend by format and returns a common `struct io_pgtable_ops` interface to IOMMU drivers.

## Important APIs/Data Structures
Exports `alloc_io_pgtable_ops()` and `free_io_pgtable_ops()`. Maintains `io_pgtable_init_table[IO_PGTABLE_NUM_FMTS]`, populated conditionally with ARM LPAE, Apple DART, and ARMv7s backend init functions. Uses `struct io_pgtable_init_fns`, `struct io_pgtable_cfg`, and `struct io_pgtable`.

## Control Flow
Allocation validates format range, checks custom allocator rules, selects backend init functions, calls backend `.alloc`, then records `fmt`, `cookie`, and a copy of `cfg` in the returned `io_pgtable`. Free flushes all TLBs through generic helpers and calls the backend `.free`.

## Dependencies
Depends on `linux/io-pgtable.h` for formats and backend declarations, Kconfig to populate available formats, and backend implementation files.

## Integration Points
This is the entry point used by IOMMU drivers to create format-specific mapping operations without knowing backend internals.

## Risks
`check_custom_allocator()` dereferences `io_pgtable_init_table[fmt]` before `alloc_io_pgtable_ops()` checks whether `fns` is non-NULL, so unsupported formats with custom allocators could fault in this subset. Free assumes the backend remains registered for `iop->fmt`.

## Test/Build Signals
Build varies by `CONFIG_IOMMU_IO_PGTABLE_*`. Runtime validation is successful backend allocation/free and KUnit/selftest coverage through ARM LPAE and v7s tests.
