# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_benchmark.c

## Purpose
Implements debugfs benchmark routines that measure CPU copy throughput among GTT and VRAM Loongson BOs.

## Important APIs/Data Structures
Key API is `lsdc_show_benchmark_copy()`. Internal copy callbacks handle GTT-to-VRAM with `memcpy_toio`, VRAM-to-GTT with `memcpy_fromio`, and GTT-to-GTT with `memcpy`. `lsdc_benchmark_copy()` allocates pinned kernel BOs, times repeated copies, frees them, and prints throughput.

## Control Flow
The benchmark allocates source and destination BOs in requested domains, records `jiffies`, runs the copy callback for a fixed iteration count, frees BOs, computes elapsed milliseconds, and prints MB/s to a DRM printer.

## Dependencies
Depends on DRM debugfs/printer APIs, Loongson BO helpers from the TTM layer, and domain string helpers.

## Integration Points
Called by `lsdc_debugfs.c` when reading the `benchmark` debugfs file. It exercises memory-manager paths and CPU mappings without changing display state.

## Risks
No allocation error checks are present before using returned BO pointers, and dividing by elapsed milliseconds can fail if time is zero. Running the benchmark can allocate and copy multiple full-HD buffers, so it is not a lightweight diagnostic.

## Test/Build Signals
Build signal is linkage with BO helper functions. Runtime signal is debugfs output reporting GTT/GTT, GTT/VRAM, and VRAM/GTT copy rates.
