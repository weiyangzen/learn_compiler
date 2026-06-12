# Research: sources/linux/kernel/dma/map_benchmark.c

## Purpose
`map_benchmark.c` implements a debugfs-driven benchmark driver for DMA map/unmap latency. It can bind to platform or PCI devices, expose a `dma_map_benchmark` debugfs ioctl endpoint, run configurable kthreads, and report average and standard-deviation latencies for single-buffer or scatter-gather DMA mapping.

## Important APIs and Data Structures
- `struct map_benchmark_data` stores user parameters, target device, debugfs entry, direction, atomic latency sums, squared sums, and loop count.
- `struct map_benchmark_ops` abstracts prepare/unprepare/initialize/map/unmap behavior for benchmark modes.
- Single-buffer mode uses `struct dma_single_map_param` and `dma_map_single()`/`dma_unmap_single()`.
- SG mode uses `struct dma_sg_map_param`, `sg_table`, `dma_map_sg()`, and `dma_unmap_sg()`.
- `map_benchmark_ioctl()` handles `DMA_MAP_BENCHMARK` requests.
- `map_benchmark_platform_driver` and `map_benchmark_pci_driver` provide binding paths.

## Control Flow
On probe, the driver allocates per-device benchmark data and creates a root debugfs file named `dma_map_benchmark`. An ioctl copies user parameters, validates mode, thread count, duration, transfer delay, NUMA node, granule, and DMA direction, temporarily sets the device DMA mask, runs `do_map_benchmark()`, restores the old mask, and copies results back.

`do_map_benchmark()` creates worker kthreads, optionally binds them to a NUMA node, clears atomic accumulators, wakes the threads, sleeps for the requested duration, stops the threads, and computes averages and standard deviations. Each worker prepares mode-specific buffers, repeatedly initializes cache-staining data, times map and unmap operations with `ktime_get()`, optionally delays to simulate DMA transfer time, accumulates timings in 100 ns units, and calls `cond_resched()`.

## Dependencies
The file depends on debugfs, DMA mapping APIs, kthreads, atomics, timekeeping, NUMA node helpers, PCI and platform driver models, scatterlist allocation, user-copy helpers, and UAPI definitions in `uapi/linux/map_benchmark.h`.

## Integration Points
The Kconfig option `DMA_MAP_BENCHMARK` builds this driver. User-space selftests or tools can open the debugfs file and issue the benchmark ioctl. It benchmarks the real DMA ops of whichever PCI or platform device is bound to this driver.

## Risks
The driver temporarily changes a device's DMA mask and must restore it even after benchmark completion; failures before restoration are guarded by validation but still sensitive. Binding a production device to this benchmark detaches it from its normal driver. High thread counts and long durations can create CPU pressure; the worker uses `cond_resched()` to reduce starvation. SG prepare has multiple allocation failure exits and must free partial pages/table state correctly.

## Test/Build Signals
Build coverage requires `CONFIG_DMA_MAP_BENCHMARK` and `DEBUG_FS`. Runtime signals include the `dma_map_benchmark` debugfs file after binding, successful ioctl validation, nonzero loop counts, average/stddev fields updated, DMA mask restoration, and clean module init/exit registration for PCI and platform drivers.
