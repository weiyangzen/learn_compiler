# Research: sources/linux/include/linux/swapops.h

## Purpose
This header defines architecture-independent encoding and decoding of swap-like entries used in PTEs and XArray/radix storage. It covers real swap entries, migration entries, device-private entries, hwpoison entries, and PTE marker entries.

## Important APIs/Data Structures
Key helpers include `swp_entry()`, `swp_type()`, `swp_offset()`, `swp_entry_to_pte()`, `radix_to_swp_entry()`, `swp_to_radix_entry()`, `pte_swp_clear_flags()`, device-private entry constructors, migration entry constructors, `make_migration_entry_young()`, `make_migration_entry_dirty()`, `make_hwpoison_entry()`, `is_hwpoison_entry()`, `make_pte_marker_entry()`, `make_pte_marker()`, `make_poisoned_swp_entry()`, and `make_guard_swp_entry()`.

## Control Flow
Callers encode a swap type and offset into `swp_entry_t` using high bits for type and low bits for offset. Conversion to PTE uses architecture hooks after converting back to arch-specific type/offset form. Migration constructors choose read, read-exclusive, or write types and may preserve A/D state if supported. Feature-disabled branches return neutral entries or build-time traps for unsupported THP migration operations.

## Dependencies
The header depends on `linux/radix-tree.h`, `linux/bug.h`, `linux/mm_types.h`, and conditionally `linux/swapfile.h`. It relies on MMU configuration, architecture swap-entry hooks, page-table helper macros, XArray value encoding, and swap type constants from `swap.h`.

## Integration Points
It integrates page fault handling, swap cache indexing, memory migration, HMM/device-private memory, userfaultfd write-protect markers, guard markers, and hwpoison handling.

## Risks
Encoding layout is ABI-like inside the kernel: type and offset bit allocation must match available XArray value bits and architecture PTE encoding. PFN-bearing entries need enough offset bits. Unsupported feature stubs can silently produce zero entries if callers are not properly gated. PTE marker interpretation can produce poison or SIGSEGV-like behavior.

## Test/Build Signals
Build signals include MMU and non-MMU configurations, migration on/off, memory failure on/off, device private on/off, and THP migration. Runtime signals include swapcache lookup correctness, migration fault wait behavior, device-private fault handling, hwpoison fault behavior, and marker handling for uffd-wp, poison, and guard cases.
