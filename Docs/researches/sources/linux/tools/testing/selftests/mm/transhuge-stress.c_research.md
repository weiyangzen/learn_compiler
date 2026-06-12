# Research: sources/linux/tools/testing/selftests/mm/transhuge-stress.c

## Purpose
This long-running stress test repeatedly allocates transparent huge pages, observes their PFNs, and splits most of each THP with `MADV_DONTNEED`. It stresses THP allocation, compaction, migration, and reuse under sustained pressure.

## Important APIs/data structures
Global `backing_fd` and `mmap_flags` choose anonymous/private or file/shared mapping mode. The main loop uses `allocate_transhuge()` and page-size helpers from `vm_util.h`, a byte map of observed hugepage PFN buckets, and timing from `clock_gettime()`.

## Control flow
`main()` checks THP enablement, derives a default virtual length from physical RAM, parses `-f`, `-d`, optional size, and `-h`, opens `/proc/self/pagemap`, maps and PMD-aligns the region, applies `MADV_HUGEPAGE`, then loops forever or until the duration expires. Each loop attempts to allocate a THP at every hugepage-sized step, records successes/failures and distinct physical pages, splits the THP except for the last base page, and prints throughput statistics.

## Dependencies
It depends on `thp_settings.h`, `vm_util.h`, `/proc/self/pagemap`, THP being enabled, `madvise(MADV_HUGEPAGE/MADV_DONTNEED)`, and optional writable backing files for `-f` mode.

## Integration points
`run_vmtests.sh` runs `./transhuge-stress -d 20` under the `thp` category. The program is a stress signal for THP allocation and split behavior rather than a fine-grained functional assertion suite.

## Risks
Without `-d`, the loop runs indefinitely. The default mapping can be very large, and although it uses virtual memory plus `MAP_NORESERVE`, it intentionally pressures memory-management paths. File-backed mode depends on the supplied file's size and filesystem behavior. The code exits as soon as duration is reached after one completed loop, which can exceed the requested time for large regions.

## Test/build signals
Build success requires THP helper and vm utility functions. Runtime pass in timed mode is a single kselftest pass result after the duration. Skips indicate THP disabled; failures report inability to open pagemap, map memory, madvise, allocate the tracking map, or split pages.
