# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_migrate.c

## Purpose
This file tests and benchmarks i915 GT migration blitter operations. It validates copy, clear, CCS copy/clear behavior, ring-space handling during PTE emission, and concurrent migrate usage across multiple kernel threads.

## Important APIs/data structures
- `intel_migrate_live_selftests()` runs functional live tests; `intel_migrate_perf_selftests()` runs performance measurements.
- `copy()` and `clear()` are generic validators parameterized by migrate/global copy or clear callbacks.
- Wrappers call `intel_migrate_copy()`, `intel_context_migrate_copy()`, `intel_migrate_clear()`, and `intel_context_migrate_clear()`.
- `intel_migrate_ccs_copy()` and `intel_context_copy_ccs()` exercise flat CCS metadata movement.
- `struct threaded_migrate` and `threaded_migrate()` drive concurrent tests.

## Control flow
Functional tests iterate representative sizes from 4 KiB through 64 MiB and CHUNK-boundary cases. Copy tests fill a source object with increasing dwords, fill the destination with inverse values, issue migrate and global copy paths, wait for the returned request, and sample each page for expected values. Clear tests fill objects, issue clears, verify sampled dwords, and when flat CCS is available verify CCS clearing by copying metadata back.

`live_emit_pte_full_ring()` creates a small-ring migrate context, fills the ring close to reserved space with no-ops behind a spinner, then calls `emit_pte()` to ensure it waits for space instead of trampling reserved space. Threaded tests spawn roughly one worker per online CPU plus one to run copy/clear paths concurrently. Perf tests measure median-ish clear/copy throughput over several passes and print MiB/s.

## Dependencies
- i915 GEM internal and LMEM object allocation, scatterlists, WW object locking, migrate context creation, request waiting, and ring command emission.
- Selftest spinner and random helpers plus kernel kthreads, timers, sort, and timing APIs.
- Flat CCS and local-memory helpers when supported by the platform.

## Integration points
- Validates the same migration helpers used for memory moves between system memory, local memory, and metadata surfaces.
- Exercises both `struct intel_migrate` convenience APIs and direct context-based migration APIs.
- Stresses ring reservation semantics around `emit_pte()`, which is central to chunked migrate command emission.

## Risks
- Memory allocation may fall back from LMEM to internal system memory, so coverage varies by platform.
- CCS tests are conditional on flat CCS and LMEM; unsupported systems skip that metadata-specific coverage.
- Concurrent tests can expose locking or interruptibility issues, especially on platforms with asynchronous GGTT binding workarounds.
- The source contains selftest-only low-level helpers and assumes migrate context ring sizes and PTE chunk sizing remain compatible.

## Test/build signals
- Build signal: depends on migrate internals, LMEM helpers, and selftest configuration.
- Runtime success is zero from live/perf entry points, request waits completing within timeout, sampled copy/clear data matching expectations, and no reserved-space assertion from `live_emit_pte_full_ring()`.
- Perf signal: `perf_clear_blt` and `perf_copy_blt` print throughput for 4 KiB, 64 KiB, 2 MiB, and 64 MiB sizes.
