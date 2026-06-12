# Research: sources/linux/arch/x86/mm/pat/cpa-test.c

## Purpose
This file is a built-in self-test for x86 change-page-attribute handling. It stress-tests direct-map attribute changes on random pages, verifies page-table splits and reversions, and checks that CPA preserves coherent page-table state.

## Important APIs/data structures
- `pageattr_test()` is the main test routine.
- `print_split()` scans the direct map with `lookup_address()` and counts 4K, large, 1G, and executable mappings.
- `change_page_attr_set()`, `change_page_attr_clear()`, and `cpa_set_pages_array()` are the exercised internal APIs.
- `struct split_state` records page-size and executable coverage statistics across the direct map.
- Uses `PAGE_CPA_TEST` based on `_PAGE_SOFTW1` to flip a software-controlled bit without changing real access semantics.

## Control flow
- `device_initcall(start_pageattr_test)` launches a kernel thread named `pageattr-test`.
- The thread sleeps for 30 seconds between passes and runs `pageattr_test()` until failure or stop.
- Each pass snapshots current direct-map structure, randomly chooses PFN ranges, applies one of three CPA entry paths, validates the resulting PTE level/bit state, then reverts all changes and compares the final state again.
- Only the first pass prints the full split statistics due to the `print` gate.

## Dependencies
- Depends on internal CPA helpers exposed only inside `set_memory.c`.
- Uses `lookup_address()`, `pfn_to_page()`, direct-map globals such as `max_pfn_mapped`, and kthread/random/vmalloc support.

## Integration points
- `set_memory.c` includes this file directly under `#ifdef CONFIG_CPA_DEBUG`, so it is coupled to non-exported CPA internals.
- Its coverage spans address-array, linear-range, and page-array CPA update paths.

## Risks
- The test intentionally mutates live direct-map attributes, so it is only suitable as a debug facility.
- It assumes detailed CPA implementation behavior, making it sensitive to internal refactors.
- Random range selection can expose intermittent failures that are hard to reproduce without capturing chosen addresses.

## Test/build signals
- Enabled only when `CONFIG_CPA_DEBUG` causes `set_memory.c` to include it.
- Success signal is the `CPA self-test:` log followed by `ok.`; failure emits warnings like `NOT PASSED. Please report.`
- Build signal is indirect: no standalone object is produced, so compilation depends on inclusion from `set_memory.c`.
