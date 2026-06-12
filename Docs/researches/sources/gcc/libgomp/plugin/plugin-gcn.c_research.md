# Research: sources/gcc/libgomp/plugin/plugin-gcn.c

## Purpose
This file is libgomp's AMD GCN offloading plugin. It discovers HSA-capable devices, dynamically loads HSA and optional HIP runtime entrypoints, initializes per-device execution state, loads and finalizes GCN images, launches OpenMP and OpenACC kernels, manages async queues, performs device memory operations, exposes interop hooks, and implements managed-memory support.

## Important APIs/Data Structures
- Runtime-dispatch tables:
  - `struct hsa_runtime_fn_info`
  - `struct hip_runtime_fn_info`
- Device and module state:
  - `struct agent_info`
  - `struct module_info`
  - `struct kernel_info`
  - `struct hsa_context_info`
  - `struct gcn_image_desc`
  - `struct hsa_kernel_description`
- Launch/queue state:
  - `struct GOMP_kernel_launch_attributes`
  - `struct kernel_dispatch`
  - `struct goacc_asyncqueue`
  - `struct queue_entry`
  - `struct kernel_launch`
  - `struct placeholder`
- Major internal helpers:
  - `init_hsa_runtime_functions`
  - `init_hsa_context`
  - `init_kernel`
  - `init_kernel_properties`
  - `run_kernel`
  - `destroy_hsa_program`
  - `destroy_module`
  - `queue_push_launch`
  - `queue_push_callback`
  - `queue_push_asyncwait`
  - `queue_push_placeholder`
  - `finalize_async_thread`
  - `maybe_init_omp_async`
  - `gcn_exec`
  - `managed_heap_create`
- Exported plugin API surface:
  - device discovery/init/fini: `GOMP_OFFLOAD_get_num_devices`, `GOMP_OFFLOAD_init_device`, `GOMP_OFFLOAD_fini_device`
  - image lifecycle: `GOMP_OFFLOAD_load_image`, `GOMP_OFFLOAD_unload_image`
  - execution: `GOMP_OFFLOAD_run`, `GOMP_OFFLOAD_async_run`, `GOMP_OFFLOAD_openacc_exec`, `GOMP_OFFLOAD_openacc_async_exec`
  - memory and accessibility: `GOMP_OFFLOAD_alloc`, `GOMP_OFFLOAD_free`, `GOMP_OFFLOAD_dev2host`, `GOMP_OFFLOAD_host2dev`, `GOMP_OFFLOAD_dev2dev`, `GOMP_OFFLOAD_memcpy2d`, `GOMP_OFFLOAD_memcpy3d`, `GOMP_OFFLOAD_memset`, `GOMP_OFFLOAD_managed_alloc`, `GOMP_OFFLOAD_managed_free`, `GOMP_OFFLOAD_is_accessible_ptr`
  - async/interop/OpenACC helpers: `GOMP_OFFLOAD_openacc_async_construct`, `GOMP_OFFLOAD_openacc_async_destruct`, `GOMP_OFFLOAD_interop`, `GOMP_OFFLOAD_get_interop_*`

## Control Flow
1. Startup begins in `init_hsa_context`, which reads environment variables, `dlopen`s the HSA runtime, resolves mandatory and optional symbols, initializes HSA, enumerates suitable GPU/CPU agents, and records driver-version metadata.
2. `GOMP_OFFLOAD_init_device` takes one discovered agent and initializes its locks, synchronous command queue, memory regions, and kernarg allocation cache.
3. `GOMP_OFFLOAD_load_image` validates the ABI version, creates `module_info` and `kernel_info` records from the static `gcn_image_desc`, attaches the module to the agent, finalizes the aggregate HSA executable, resolves global-variable and function tables, installs indirect-function maps, and runs `_init_array` if present.
4. First-use kernel setup happens lazily through `init_kernel` and `init_kernel_properties`, which query the frozen executable for kernel object handles and segment sizes.
5. Synchronous execution enters via `GOMP_OFFLOAD_run` for OpenMP or `gcn_exec` for OpenACC, computes launch attributes, then calls `run_kernel`.
6. `run_kernel` acquires module-read protection, adjusts launch dimensions to resource limits, builds an AQL dispatch packet in the HSA queue, configures ephemeral memory and kernel arguments, and submits the packet to the device queue.
7. Asynchronous OpenMP and OpenACC execution reuse `goacc_asyncqueue`: queue helpers enqueue launches, copies, waits, callbacks, and placeholders; the background `drain_queue` thread serially executes them until `finalize_async_thread` requests shutdown.
8. Memory APIs use HSA copy/allocation calls directly, with wrappers for driver quirks, optional 2D/3D async-rect copies, and a managed-memory path that builds coarse-grained SVM heaps via `managed_heap_create`.
9. Teardown flows through `GOMP_OFFLOAD_unload_image`, `destroy_module`, `destroy_hsa_program`, and `GOMP_OFFLOAD_fini_device`, including `_fini_array` execution, queue destruction, cache cleanup, and lock destruction.

## Dependencies
- System and runtime libraries:
  - HSA/ROCr headers: `hsa.h`, `hsa_ext_amd.h`
  - dynamic loading via `dlfcn.h`
  - pthreads, signals, `mmap`, `unistd`
  - optional HIP runtime loaded at runtime
- libgomp/plugin headers:
  - `libgomp-plugin.h`
  - `gomp-constants.h`
  - `oacc-plugin.h`
  - `oacc-int.h`
  - `alloc_cache.h`
  - `config/gcn/libgomp-gcn.h`
- Generated/device-description inputs:
  - `../../gcc/config/gcn/gcn-devices.def`
  - `struct gcn_image_desc` and embedded kernel metadata from mkoffload output
- Optional host-side indirect-map helper:
  - `build-target-indirect-htab.h`

## Integration Points
- This file is the concrete backend behind libgomp's generic offload plugin ABI for the `gcn` target.
- It bridges compiler-produced code objects and metadata (`gcn_image_desc`, offload symbol tables, indirect-function tables) into runtime-launchable HSA executables.
- OpenMP integration uses `GOMP_OFFLOAD_*` entrypoints for device management, kernel launch, reverse-offload tables, `omp_target_is_accessible`, and async target tasks.
- OpenACC integration reuses the same agent and queue infrastructure, with `gcn_exec` translating gang/worker/vector dimensions into HSA grid/workgroup sizes.
- Interop support exposes HSA queue and HIP stream/device/context handles to external consumers through `GOMP_OFFLOAD_interop` and `GOMP_OFFLOAD_get_interop_*`.
- Managed memory and simple allocator usage tie this file to plugin-side mutex and allocator support code.

## Risks
- The file is large and cross-cuts many concerns: runtime loading, ELF/image handling, queueing, launch packet construction, memory management, and profiling. That makes local changes prone to unintended regressions.
- Concurrency is nontrivial: module lifetime is protected with an rwlock, kernel initialization with per-kernel mutexes, async queues with mutex/cond pairs, and some comments explicitly flag unresolved thread-safety questions such as `maybe_init_omp_async`.
- Runtime compatibility depends on many dynamically resolved HSA/HIP symbols and device-specific ISA checks; failures often surface only on particular driver/device combinations.
- There are acknowledged edge cases and FIXME markers, including multi-kernel indirect-map lifetime and some managed-memory/device-mismatch cases.
- Workarounds such as `hsa_memory_copy_wrapper` indicate driver/runtime quirks are part of the steady-state design, so behavior may change with driver updates.
- Image loading assumes a single `agent->module` and rebuilds/destroys the aggregate executable around module lifecycle operations, which constrains multi-image behavior.

## Test/Build Signals
- Build-time health depends on successful compilation against HSA headers and libgomp plugin headers, but many important paths are only validated at runtime because HSA/HIP symbols are resolved dynamically.
- Device discovery, image load/unload, OpenMP target launch, OpenACC async queues, memory-copy helpers, and interop entrypoints all need hardware-backed or simulator-backed integration tests to get meaningful coverage.
- Debugging facilities such as `GCN_DEBUG`, HSA symbol dumps, region dumps, and explicit warning/fatal paths suggest the maintainers expect field diagnostics to be important.
- The inclusion of constructor/destructor kernel handling, reverse-offload table extraction, and indirect-function map setup means regression tests for offload image ABI compatibility are especially valuable.
