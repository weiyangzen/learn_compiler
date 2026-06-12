# Research: sources/linux/tools/testing/selftests/mm/memory-failure.c

## Purpose
This harness tests memory-failure injection through `MADV_HWPOISON` and `MADV_SOFT_OFFLINE` for anonymous memory and clean or dirty page-cache mappings. It verifies resulting SIGBUS behavior, PFN replacement, hardware-poison flags, and `HardwareCorrupted` accounting.

## Important APIs/data structures
`enum inject_type` distinguishes hard and soft injection. `enum result_type` names expected outcomes by mapping type. The `memory_failure` fixture stores page size, original PFN, proc fds, corrupted-size baseline, and a `triggered` guard. Helpers from `vm_util.h` include `pagemap_get_pfn()`, `pagemap_is_swapped()`, `pageflags_get()`, `get_hardware_corrupted_size()`, `unpoison_memory()`, and `FORCE_READ`.

## Control flow
Fixture setup installs a SIGBUS handler and opens `/proc/self/pagemap` and `/proc/kpageflags`. Each test prepares memory, records the PFN and corruption baseline, injects either hard or soft failure once, forces a read, then checks the expected result. Cleanup unpoisons the original PFN and verifies flags/accounting return to baseline.

## Dependencies
The test depends on kernel memory-failure support, privileged proc interfaces, `MADV_HWPOISON`, `MADV_SOFT_OFFLINE`, and non-tmpfs file-backed mappings for page-cache tests. It uses `statfs()` to skip tmpfs because tmpfs behavior is unsupported for these page-cache checks.

## Integration points
This is a harness-based mm selftest. It ties user-visible madvise injection APIs to low-level PFN state through procfs and kpageflags, so it validates both ABI behavior and kernel accounting.

## Risks
It can be skipped or fail under restricted permissions because PFN and kpageflags access are commonly gated. Hard-poison tests intentionally generate SIGBUS and depend on exact `siginfo_t` fields. Filesystem choice affects page-cache coverage.

## Test/build signals
`TEST_HARNESS_MAIN` runs three mapping tests across two injection variants. Expected hard anonymous and dirty page-cache cases receive SIGBUS; expected soft and clean page-cache cases preserve contents with a changed backing PFN.
