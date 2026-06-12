# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_benchmark.c

## Purpose
This file implements a simple internal AMDGPU buffer-copy benchmark. It allocates source and destination BOs in selected memory domains, repeatedly copies between their GPU addresses, waits for each copy fence, measures elapsed time, and logs throughput for predefined benchmark modes.

## Important APIs/Data Structures
- `amdgpu_benchmark()` is the public entry point. It selects test modes 1 through 8 or returns `-EINVAL` for unknown modes.
- `amdgpu_benchmark_move()` allocates kernel BOs in source/destination domains, invokes copy timing, logs errors, and frees BOs.
- `amdgpu_benchmark_do_move()` serializes use of `adev->mman.default_entity`, submits `amdgpu_copy_buffer()` operations, waits on DMA fences, and returns elapsed milliseconds.
- `amdgpu_benchmark_log_results()` computes kB/ms throughput and logs Mb/s and MB/s.
- Constants define 1024 iterations and 17 common display-size buffer modes.

## Control Flow
- The public benchmark locks `adev->benchmark_mutex` so only one benchmark run executes per device.
- Test 1 runs 1 MiB GTT-to-VRAM and VRAM-to-GTT copies; test 2 runs 1 MiB VRAM-to-VRAM; tests 3-5 sweep powers-of-two GPU pages up to 16384 pages; tests 6-8 sweep common framebuffer sizes.
- Each move allocates source and destination BOs, checks `adev->mman.buffer_funcs`, submits synchronous copy iterations on the default entity, logs timing, and frees both BOs even after errors.

## Dependencies
- Uses AMDGPU BO kernel allocation/free helpers, `amdgpu_copy_buffer()`, DMA fences, memory domains, the memory-manager default entity, and device logging.
- Depends on DRM AMDGPU domain constants from `drm/amdgpu_drm.h`.

## Integration Points
- This routine is typically invoked by driver debug or module benchmark plumbing to measure copy throughput across VRAM and GTT.
- It exercises the same copy engine path and BO memory placement used by normal GPU buffer moves.

## Risks
- Throughput divides by `time_ms`; extremely fast or mocked runs with zero elapsed milliseconds would divide by zero.
- The benchmark waits after every copy, measuring synchronous round-trip overhead rather than pure queued throughput.
- It serializes the default entity for the whole timing loop, which is good for isolation but can block other default-entity users during benchmark execution.
- If `buffer_funcs` is absent, moves silently skip timing and return the previous status.

## Test/Build Signals
- Compile coverage comes from core AMDGPU builds with buffer copy support.
- Runtime signals are `dev_info()` benchmark logs for selected modes and error logs on BO allocation/copy failures.
- Tests should cover all mode numbers, invalid mode handling, allocation failure cleanup, and systems with or without copy buffer functions.
