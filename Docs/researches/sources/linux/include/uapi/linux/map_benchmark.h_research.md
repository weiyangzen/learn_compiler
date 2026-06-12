# Research: sources/linux/include/uapi/linux/map_benchmark.h

## Purpose
This header defines the DMA mapping benchmark userspace ABI used to measure map/unmap latency under selected thread, NUMA, direction, and scatter-gather settings.

## Important APIs/data structures
- `DMA_MAP_BENCHMARK` is an `_IOWR('d', 1, struct map_benchmark)` ioctl that both accepts configuration and returns results.
- Limits include `DMA_MAP_MAX_THREADS`, `DMA_MAP_MAX_SECONDS`, and `DMA_MAP_MAX_TRANS_DELAY`.
- Direction constants define bidirectional, to-device, and from-device DMA mapping directions.
- Benchmark modes distinguish single-page style mapping from scatter-gather mode.
- `struct map_benchmark` returns average map/unmap latency in 100 ns units and standard deviations, and accepts fields for thread count, duration, NUMA node, DMA address bits, direction, simulated DMA transfer time, granule, mode, and reserved expansion bytes.

## Control flow
Userspace fills `struct map_benchmark` with benchmark parameters, issues `DMA_MAP_BENCHMARK`, and reads the populated latency/statistical result fields after the kernel benchmark completes. In single mode, `granule` means pages per map/unmap operation; in SG mode, it means scatterlist entries.

## Dependencies
The header includes `linux/types.h` for fixed-width fields and uses ioctl/time macros (`_IOWR`, `NSEC_PER_MSEC`) that must be visible through the surrounding include environment.

## Integration points
It integrates with DMA mapping benchmark tooling, IOMMU/DMA API performance validation, NUMA-aware tests, and device or module code that exposes the benchmark ioctl.

## Risks
Benchmark results are environment-dependent, so tests should validate behavior and plausible ranges rather than fixed performance values. Callers must respect maximum thread/runtime/transfer-delay limits and zero reserved expansion bytes for forward compatibility. Include-order fragility is possible because the header uses `_IOWR` and `NSEC_PER_MSEC` without including their defining headers directly.

## Test/build signals
Signals include UAPI compile tests, ioctl smoke tests for valid benchmark configurations, invalid-argument tests for limits and modes, NUMA/direction coverage, SG versus single-mode runs, and result checks for nonzero/sane latency fields.
