# Research: sources/linux/tools/testing/selftests/mm/ksm_tests.c

## Purpose
This selftest exercises Kernel Samepage Merging behavior through both per-range `madvise(MADV_MERGEABLE)` and process-wide `prctl(PR_SET_MEMORY_MERGE)` modes. It validates page merge, automatic unmerge after writes, zero-page handling, NUMA merge policy, and timing-oriented merge/unmerge/COW measurements.

## Important APIs/data structures
The central data structure is `struct ksm_sysfs`, which snapshots KSM tunables under `/sys/kernel/mm/ksm/` so tests can restore them. `enum ksm_merge_type` selects madvise-based or prctl-based merge enablement, and `enum ksm_test_name` selects the scenario. Helper APIs include `ksm_read_sysfs()`, `ksm_write_sysfs()`, `allocate_memory()`, `ksm_merge_pages()`, `ksm_do_scan()`, `assert_ksm_pages_count()`, and NUMA helpers based on libnuma.

## Control flow
`main()` parses options, checks that KSM sysfs exists, saves tunables, forces aggressive scanning, dispatches one selected test, restores tunables, and returns a kselftest status. Merge tests allocate duplicate anonymous pages, enable merging, wait for two full scans, and compare `pages_shared`/`pages_sharing`. Timing tests measure elapsed `CLOCK_MONOTONIC_RAW` time around KSM scans or COW writes.

## Dependencies
The file depends on kselftest helpers, `vm_util.h`, `thp_settings.h`, libnuma, KSM sysfs files, `/proc/self/ksm_stat`, `/proc/self/pagemap`, transparent hugepage support for the hugepage timing path, and `PR_SET_MEMORY_MERGE` availability for prctl mode.

## Integration points
It integrates with the mm selftests as a command-line test binary whose options select specific KSM scenarios. It directly mutates global KSM sysfs state and therefore must restore tunables on exit. It also uses THP utilities to allocate mostly hugepage-backed ranges for merge performance measurement.

## Risks
The test is sensitive to permissions, KSM kernel configuration, NUMA availability, THP availability, and timing limits. It changes system-wide KSM tunables, so early exits before restoration can affect later tests. The source also contains duplicated lines in a few helper bodies, so maintainers should inspect control flow carefully when changing it.

## Test/build signals
A pass returns `KSFT_PASS`; unsupported KSM or insufficient NUMA/THP features return `KSFT_SKIP` for affected paths. Build signals include successful compilation with libnuma and access to kernel headers defining KSM and prctl constants. Runtime pass signals are printed `OK` messages, measured throughput lines for timing modes, and kselftest exit status.
