# Research: sources/linux/drivers/gpu/drm/radeon/radeon_benchmark.c

## Purpose

This file implements radeon buffer-object copy benchmarks. It allocates source and destination BOs in selected memory domains, pins them, repeatedly copies between them with DMA and/or blit engines, waits for fences, measures elapsed time, and logs throughput for fixed or swept buffer sizes.

## Important APIs/Data Structures

- `radeon_benchmark()` is the public entry point, selecting benchmark scenarios by `test_number`.
- `radeon_benchmark_move()` allocates, reserves, pins, benchmarks, unpins, and releases the source/destination BO pair.
- `radeon_benchmark_do_move()` performs repeated `radeon_copy_dma()` or `radeon_copy_blit()` operations and waits on each returned `radeon_fence`.
- `radeon_benchmark_log_results()` computes and prints throughput in Mb/s and MB/s.
- Constants define copy method IDs, `RADEON_BENCHMARK_ITERATIONS` as 1024, and a list of 17 common display-mode-sized buffers.

## Control Flow

- `radeon_benchmark()` maps test numbers 1-8 to copy-domain scenarios: GTT-to-VRAM, VRAM-to-GTT, VRAM-to-VRAM, power-of-two page-size sweeps, or common-mode-size sweeps.
- Each move creates source and destination BOs in requested `RADEON_GEM_DOMAIN_*` domains, reserves and pins them to get GPU addresses, then benchmarks DMA if `rdev->asic->copy.dma` is available and blit if `rdev->asic->copy.blit` is available.
- The copy loop records start/end jiffies, submits one copy per iteration, waits synchronously on the fence, unreferences the fence, and returns elapsed milliseconds or a negative error.
- Cleanup attempts to reserve each BO, unpin it if reservation succeeds, unreserve, unref, and log a generic benchmark error if the last tracked error is nonzero.

## Dependencies

- Depends on radeon BO management (`radeon_bo_create()`, reserve, pin, unpin, unreserve, unref), copy engines (`radeon_copy_dma()`, `radeon_copy_blit()`), and fence waiting.
- Uses GEM memory-domain flags from `radeon_drm.h` and GPU page sizing from radeon core headers.
- Uses Linux `jiffies`, `jiffies_to_msecs()`, and DRM logging.
- Depends on the ASIC copy function-table flags to know which copy paths are available.

## Integration Points

- Invoked by radeon test/debug paths that pass a benchmark test number.
- Exercises the same BO placement, GPU-address pinning, copy engine submission, reservation object, and fence paths used by normal buffer moves.
- Throughput output is emitted through DRM logs rather than returned to callers.

## Risks

- The benchmark is synchronous and runs 1024 fence waits per size/method, so larger sweeps can stall the caller for a long time.
- Throughput divides by elapsed milliseconds; the code only logs when time is greater than zero, but very short timings are skipped.
- Cleanup logs only a generic error and may overwrite earlier error context with later cleanup reservation results.
- BO pinning in fixed domains can fail under memory pressure or insufficient VRAM/GTT availability.
- Results depend heavily on current GPU power state and engine availability, so they are diagnostic rather than stable performance guarantees.

## Test/Build Signals

- Build signal: requires BO, fence, and copy helper prototypes from the radeon core.
- Runtime signal: successful tests produce `radeon:` DRM_INFO lines showing method, iteration count, buffer size, source/destination domains, elapsed time, and throughput.
- Failure signal: unknown test numbers log `Unknown benchmark`; invalid copy method logs `Unknown copy method`; allocation, pinning, copy, or fence errors end the move and log `Error while benchmarking BO move.`
