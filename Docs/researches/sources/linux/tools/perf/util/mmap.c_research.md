# Research: sources/linux/tools/perf/util/mmap.c

## Purpose
`mmap.c` manages perf event ring-buffer mappings for perf tools. It wraps libperf mmap setup/teardown, optional AUX trace mapping hooks, optional asynchronous I/O buffers, compression scratch buffers, and CPU/NUMA affinity masks.

## Important APIs/data structures
The public functions are `mmap__mmap`, `mmap__munmap`, `mmap__mmap_len`, `mmap_cpu_mask__scnprintf`, and `perf_mmap__push`. Weak AUX callbacks (`auxtrace_mmap__mmap`, `auxtrace_mmap__munmap`, `auxtrace_mmap_params__init`, `auxtrace_mmap_params__set_idx`) allow auxtrace code to override behavior. `struct mmap` and `struct mmap_params` are declared in the header and combine `perf_mmap`, AUX state, AIO state, compression state, and affinity data.

## Control flow
`mmap__mmap` first maps the kernel ring buffer through `perf_mmap__mmap`. It then builds an affinity mask when requested, initializes zstd compression, allocates an extra data buffer when compression is active without AIO, maps AUX trace buffers, and finally initializes AIO control blocks and backing buffers when AIO support is compiled in. `mmap__munmap` reverses those resources. `perf_mmap__push` reads available ring-buffer data, handles wraparound in up to two pushes, advances the start pointer, and consumes the data through libperf.

## Dependencies
It depends on libperf mmap APIs, perf CPU maps, Linux bitmap helpers, zstd compression helpers, optional POSIX AIO, optional NUMA `mbind`, auxtrace hooks, and global page size from internal libperf support.

## Integration points
Record/top-style data paths use this module to receive events from perf fds. Compression and AIO recording paths use the `aio` and `zstd_data` fields. AUX tracing uses the weak hook points to attach side buffers to the same mmap lifecycle.

## Risks
Resource cleanup is delicate because failed setup after the kernel mmap may leave affinity masks, compression state, data buffers, AUX mappings, or AIO buffers partially initialized. NUMA binding is optional and can fail independently. `perf_mmap__push` must handle wraparound exactly; incorrect start/end accounting can lose samples or corrupt output.

## Test/build signals
Build coverage should include configurations with and without `HAVE_AIO_SUPPORT`, `HAVE_LIBNUMA_SUPPORT`, compression, and AUX trace support. Runtime signals include successful `perf record`, compressed record output, AIO record paths, AUX tracing, and debug output at `verbose == 2` for affinity masks.
