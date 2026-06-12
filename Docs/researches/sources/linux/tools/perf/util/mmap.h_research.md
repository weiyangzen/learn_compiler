# Research: sources/linux/tools/perf/util/mmap.h

## Purpose
`mmap.h` defines perf's higher-level mmap state on top of libperf's `perf_mmap`. It exposes the mapping lifecycle and push helpers used by event recording and streaming code.

## Important APIs/data structures
`struct mmap_cpu_mask` holds a bitset and bit count for CPU or NUMA affinity. `struct mmap` embeds `struct perf_mmap core`, AUX trace mmap state, optional POSIX AIO control block arrays, compression state, affinity mask, and an optional data buffer. `struct mmap_params` wraps `perf_mmap_param`, AUX trace parameters, flush behavior, AIO block count, affinity mode, and compression level. Public functions are `mmap__mmap`, `mmap__munmap`, `mmap__mmap_len`, `mmap_cpu_mask__scnprintf`, `perf_mmap__read_forward`, and `perf_mmap__push`.

## Control flow
Callers fill `mmap_params`, call `mmap__mmap` for a perf fd/CPU pair, repeatedly read or push data, and then call `mmap__munmap`. The push API delegates actual output handling to a callback that receives contiguous buffer fragments.

## Dependencies
The header includes libperf internal mmap definitions, Linux types/bitops, perf CPU maps, AUX trace definitions, and compression helpers. When AIO is enabled it includes `<aio.h>` and stores `aiocb` data.

## Integration points
This is used by record/report infrastructure that needs direct access to perf ring buffers. AUX trace and compressed recording paths depend on the extra fields beyond `perf_mmap`.

## Risks
The structure layout changes with `HAVE_AIO_SUPPORT`, so callers must respect conditional fields. The `MMAP_CPU_MASK_BYTES` macro assumes a valid `nbits` value. Ownership of `affinity_mask.bits`, AIO buffers, and `data` belongs to `mmap__munmap`.

## Test/build signals
Compile-time signals come from AIO and non-AIO builds. Runtime signals include successful ring-buffer setup, AUX trace mmap setup, compressed data flushing, and no leaks under repeated mmap/unmap cycles.
