# Research: sources/linux/tools/testing/selftests/mm/soft-dirty.c

## Purpose
This selftest validates soft-dirty pagemap semantics for normal pages, VMA reuse, THP mappings, `mprotect()` transitions, file-backed mappings, and VMA merges.

## Important APIs/data structures
The test uses `/proc/self/pagemap` through `pagemap_is_softdirty()` and clears state through `clear_softdirty()` from `vm_util.h`. Test functions include `test_simple()`, `test_vma_reuse()`, `test_hugepage()`, `test_mprotect()`, `test_mprotect_anon()`, `test_mprotect_file()`, and `test_merge()`.

## Control flow
`main()` checks `softdirty_supported()`, opens pagemap, sets a 19-result plan, and runs the scenario functions. The simple loop repeatedly clears soft-dirty state, writes a page, and verifies the bit. Later tests assert that new VMAs are soft-dirty, THPs propagate the bit, protection changes do not re-dirty pages by themselves, rewrites do, and VMA merging preserves soft-dirty state across remap and mprotect-induced merges.

## Dependencies
It depends on `kselftest.h`, `vm_util.h`, `thp_settings.h`, `/proc/self/pagemap`, `/proc/self/clear_refs` via utility helpers, and THP sysfs for huge-page checks. File-backed tests create and unlink `./soft-dirty-test-file`.

## Integration points
`run_vmtests.sh` runs `./soft-dirty` under the `soft_dirty` category when the binary exists. The test covers kernel pagemap reporting and VM_SOFTDIRTY propagation through VMA lifecycle operations.

## Risks
THP subtests can skip if THP is disabled or allocation does not produce a huge page. Address reuse in `test_vma_reuse()` is not guaranteed, so that assertion can skip. The VMA merge tests use fixed MAP_FIXED layouts and depend on expected merge compatibility rules.

## Test/build signals
Build success requires the vm utility helpers and THP settings helper. Runtime success is 19 planned kselftest results; skips identify unsupported soft-dirty, unavailable THP, failed address reuse, or file open issues. Failures point to incorrect pagemap soft-dirty state after writes, clears, protection changes, or VMA merges.
