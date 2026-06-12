# Research: sources/gcc/libgomp/plugin/plugin-nvptx.c

## Purpose
This file is the NVPTX/CUDA libgomp offload plugin implementation. It adapts libgomp's generic `GOMP_OFFLOAD_*` and OpenACC plugin hooks to the CUDA Driver API, handling device discovery, context selection, PTX linking and module loading, kernel launch, device memory management, async queues, interop, and reverse offload support.

## Important APIs/Data Structures
- `struct cuda_lib_s`: optional `dlopen`/`dlsym` table used when libcuda is loaded dynamically instead of being linked directly.
- `struct ptx_device`: per-device state, including `CUcontext`, `CUdevice`, capability flags, loaded images, deferred frees, cached OpenMP soft stacks, and reverse-offload data.
- `struct ptx_image_data`: tracks one loaded PTX image, its `CUmodule`, and the function descriptor array.
- `struct targ_fn_descriptor`: cached runtime descriptor for each loaded kernel, storing `CUfunction`, launch metadata, register count, and thread/block limits.
- `struct goacc_asyncqueue`: OpenACC async queue wrapper around a `CUstream`.
- `nvptx_tdata_t`: on-image header describing PTX objects, global variables, functions, and indirect functions emitted by `mkoffload`.
- Major entry points: `GOMP_OFFLOAD_get_num_devices`, `GOMP_OFFLOAD_init_device`, `GOMP_OFFLOAD_load_image`, `GOMP_OFFLOAD_run`, `GOMP_OFFLOAD_alloc/free`, OpenACC async/copy hooks, and interop getters.

## Control Flow
- Initialization starts in `nvptx_init`, which initializes CUDA, records the driver version string, and sizes the `ptx_devices` table.
- `GOMP_OFFLOAD_get_num_devices` can run before full plugin setup; it performs a minimal `cuInit` and validates `omp_requires` capabilities, enabling `using_usm` only if every device reports pageable memory access.
- `GOMP_OFFLOAD_init_device` acquires `ptx_dev_lock`, calls `nvptx_open_device`, reads environment overrides such as `GOMP_NVPTX_LOWLAT_POOL`, and stores the resulting `ptx_device`.
- `nvptx_open_device` either reuses the current CUDA context or creates one, queries device attributes, validates assumptions such as warp size `32`, configures optional native stack size from `GOMP_NVPTX_NATIVE_GPU_THREAD_STACK_SIZE`, and initializes image/free-list/soft-stack state.
- `GOMP_OFFLOAD_load_image` validates the embedded offload version, attaches the calling thread to the device context, JIT-links PTX with `link_ptx`, loads functions/globals into a target table, optionally builds and uploads the indirect-function mapping, initializes reverse-offload plumbing, sets `__nvptx_clocktick`, and runs global constructors if present.
- Kernel execution uses either `nvptx_exec` for OpenACC launches or `GOMP_OFFLOAD_run` for OpenMP target regions. `GOMP_OFFLOAD_run` parses target arguments, adjusts launch bounds, allocates/reuses OpenMP soft stacks, launches the kernel, and optionally services reverse-offload requests until the stream completes.
- Memory allocation flows through `cleanup_and_alloc`, which first drains deferred frees and optionally releases cached soft stacks before retrying `cuMemAlloc`/`cuMemAllocManaged`.
- Deallocation uses `nvptx_free`; if CUDA reports `CUDA_ERROR_NOT_PERMITTED` in callback context, the pointer is queued in `ptx_device->free_blocks` for later cleanup.
- Unload and shutdown go through `GOMP_OFFLOAD_unload_image` and `GOMP_OFFLOAD_fini_device`, which run device destructors, unload modules, free cached state, and destroy the CUDA context if the plugin created it.

## Dependencies
- Internal libgomp/offload headers: `libgomp-plugin.h`, `oacc-plugin.h`, `gomp-constants.h`, `oacc-int.h`, `config/nvptx/libgomp-nvptx.h`.
- CUDA Driver API headers and symbols, optionally accessed through `dlopen`.
- POSIX/threading support: `pthread.h`, `dlfcn.h`, `unistd.h`, `errno.h`, `assert.h`.
- `secure_getenv.h` for environment-variable reads that avoid trusting SUID/SGID execution.
- `build-target-indirect-htab.h` when `USE_HASHTAB_LOOKUP_FOR_INDIRECT` is enabled.

## Integration Points
- Implements the libgomp plugin ABI via the exported `GOMP_OFFLOAD_*` functions.
- Serves both OpenMP offload and OpenACC runtime paths from the same CUDA-device abstraction.
- Consumes image metadata emitted by the GCC offload toolchain and maps it to `CUmodule`/`CUfunction` objects.
- Publishes CUDA device/context/stream handles through OpenACC and OpenMP interop APIs.
- Hooks OpenACC profiling notifications on successful device alloc/free and kernel-enqueue events.
- Honors runtime tuning through `GOMP_NVPTX_JIT`, `GOMP_NVPTX_LOWLAT_POOL`, and `GOMP_NVPTX_NATIVE_GPU_THREAD_STACK_SIZE`.

## Risks
- Context management is thread-sensitive; incorrect push/pop behavior would break multi-threaded host use or interop with pre-existing CUDA contexts.
- Several paths assume NVIDIA invariants such as unified addressing and warp size `32`; unsupported hardware or API changes would fail hard.
- Deferred frees in callback context rely on later cleanup paths running; leaks are possible if cleanup is skipped.
- The indirect-function hash-table path has an explicit FIXME for multi-kernel load/unload handling.
- Soft-stack caching trades memory for speed; oversized cached allocations may increase memory pressure or interact badly with low-memory recovery.
- Many failures are fatal (`GOMP_PLUGIN_fatal`), so malformed images or CUDA API mismatches can terminate the process instead of degrading gracefully.

## Test/Build Signals
- Build-time conditionals cover CUDA version differences, static vs dynamic CUDA linking, and optional secure-getenv support.
- Version compatibility is checked at image load/unload with `GOMP_VERSION_DEV(version)`.
- The file contains many `assert` and explicit CUDA error checks, which act as strong runtime sanity signals.
- No standalone tests live in this file; validation is mostly through successful plugin compilation, PTX image loading, and end-to-end OpenMP/OpenACC offload execution.
