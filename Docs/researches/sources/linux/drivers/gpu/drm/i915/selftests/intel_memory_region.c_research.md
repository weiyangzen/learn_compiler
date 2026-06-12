# Research: sources/linux/drivers/gpu/drm/i915/selftests/intel_memory_region.c

## Purpose
Tests mock and live i915 memory-region behavior, including buddy allocation, reservation, contiguous allocation, page-size alignment, mappable IO sizing, LMEM creation/clearing, CPU/GPU writes, and memcpy performance across regions.

## Important APIs/Data Structures
- `intel_memory_region`, `drm_i915_gem_object`, `i915_ttm_buddy_resource`, `gpu_buddy`, scatterlists.
- Mock helpers: `close_objects()`, `igt_object_create()`, `igt_object_release()`, `is_contiguous()`.
- Live helpers: `igt_gpu_write_dw()`, `igt_cpu_check()`, `igt_gpu_write()`, `random_engine_class()`.
- Entrypoints: `intel_memory_region_mock_selftests()`, `intel_memory_region_live_selftests()`, `intel_memory_region_perf_selftests()`.

## Control Flow
Mock tests create a mock region and exercise filling, random reservation, contiguous allocation under fragmentation, splintered non-power-of-two regions, scatterlist max segment limits, and IO/mappable-size accounting. Live tests skip devices without LMEM or wedged GTs, then create LMEM objects, verify page-size alignment, test CPU-clear semantics, write/check data through CPU and GPU paths, and clean pages between iterations. Perf tests iterate all source/destination memory regions, map with WB/WC types, copy fixed sizes with several copy routines, sort timing samples, and report bandwidth.

## Dependencies
Depends on mock GEM device/region support, GEM region and LMEM APIs, TTM buddy resources, GPU buddy, engine/context helpers, migrate/fill utilities, `i915_memcpy_from_wc`, random helpers, and `igt_flush_test`.

## Integration Points
Registered as `memory_region` in mock and live registries and as `region` in the perf registry. It directly validates the memory backend used by GEM object creation and LMEM workflows.

## Risks
Large mock sizes such as multi-gigabyte regions are virtual allocator stressors but still risk allocation pressure in metadata paths. Contiguous and max-segment tests depend on page-size and scatterlist constraints. Live write tests rely on suitable copy engines and may skip if the hardware lacks them. Perf measurements can be noisy and intentionally ignore impossible zero/negative samples.

## Test/Build Signals
Failures print allocation, contiguity, size, alignment, CPU check, and bandwidth diagnostics. `-ENXIO`, `-E2BIG`, and `-ENOMEM` are sometimes treated as skip-like resource limits; unexpected errors propagate. Build failures show drift in GEM region, TTM buddy, or LMEM APIs.
