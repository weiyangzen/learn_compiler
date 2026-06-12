# Research: sources/linux/include/linux/leafops.h

## Purpose
`leafops.h` abstracts software-defined page-table leaf entries through `softleaf_t`. It lets memory-management code interpret non-present PTE/PMD encodings for swap, migration, device-private memory, hardware poison, and PTE markers without directly coupling every caller to architecture-specific PTE bit layouts.

## Important APIs/Data Structures
`enum softleaf_type` classifies `SOFTLEAF_NONE`, swap, migration read/write/read-exclusive, device-private read/write/exclusive, hardware poison, and marker entries. Helpers convert between page-table entries and soft leaves (`softleaf_from_pte`, `softleaf_to_pte`, `softleaf_from_pmd`), classify entries (`softleaf_is_swap`, `softleaf_is_migration*`, `softleaf_is_device_private*`, `softleaf_is_hwpoison`, `softleaf_is_marker`), extract marker and PFN/page/folio information (`softleaf_to_marker`, `softleaf_has_pfn`, `softleaf_to_pfn`, `softleaf_to_page`, `softleaf_to_folio`), and validate marker/PMD states (`pte_is_marker`, `pte_is_uffd_wp_marker`, `pmd_is_valid_softleaf`).

## Control Flow
The file is inline-heavy. A PTE or PMD is converted to `softleaf_t` only if it is non-present and non-none. Type detection shifts by `LEAF_TYPE_SHIFT` and compares against swap type ranges or configured special swap encodings. Optional sections compile in migration, device-private, hardware-poison, transparent-hugepage migration, and userfaultfd marker behavior. Unsupported or unknown encodings warn once and fall back to `SOFTLEAF_NONE`.

## Dependencies
It depends on `mm_types.h`, `swapops.h`, and `swap.h`, plus a broad set of MM configuration symbols: `CONFIG_MMU`, `CONFIG_MIGRATION`, `CONFIG_DEVICE_PRIVATE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, and userfaultfd marker support through swap marker helpers.

## Integration Points
MM fault handling, migration, swap, device-private memory, hardware-poison recovery, and userfaultfd marker paths can use these helpers to reason about non-present page-table entries. Architecture conversion hooks such as `__pte_to_swp_entry`, `swp_entry_to_pte`, and PMD equivalents provide the hardware-specific bridge.

## Risks
The file temporarily aliases `softleaf_t` with `swp_entry_t` encoding, so bit layout changes in swap entries affect all helpers. Misclassifying a present entry as a soft leaf would corrupt fault behavior. Config-dependent stubs can silently return false or none, so callers must be correct under all MM configurations.

## Test/Build Signals
Important builds include MMU/no-MMU where applicable, migration enabled/disabled, device-private memory, memory failure, THP migration, and userfaultfd. Runtime signals include swap faults, migration entries, device-private migration, poisoned page handling, guard/uffd markers, and PMD-level migration tests.
