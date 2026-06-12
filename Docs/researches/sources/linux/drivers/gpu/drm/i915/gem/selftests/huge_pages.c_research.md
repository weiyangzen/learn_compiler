# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/huge_pages.c

## Purpose
This file exercises i915 GEM huge-page handling in mock and live selftests. It builds real and fake GEM objects with controlled scatter-gather layouts, binds them through PPGTT address spaces, and verifies that requested, physical, DMA, and GTT page-size choices remain consistent across 64K, 2M, compact, mixed, fallback, shrink, and write-through scenarios.

## Important APIs/Data Structures
Key object helpers are `huge_pages_object()`, `fake_huge_pages_object()`, `get_huge_pages()`, `fake_get_huge_pages()`, and `fake_get_huge_pages_single()`. The file defines `huge_page_ops`, `fake_ops`, and `fake_ops_single` to install custom GEM object page providers. Validation centers on `igt_check_page_sizes()`, GPU write helpers `gpu_write()` and `igt_gpu_fill_dw()`, and CPU verification through `cpu_check()`. The main exported entry points are `i915_gem_huge_page_mock_selftests()` and `i915_gem_huge_page_live_selftests()`.

## Control Flow
Mock tests create a mock GEM device and PPGTT, then run page-size support exhaustion, memory-region huge-page, and misaligned-DMA cases. Live tests create contexts with PPGTTs, allocate objects from shmem, internal, system, and local memory helpers, bind VMAs, run page-size checks, optionally write via GPU engines, and read back from CPU mappings. Many loops deliberately vary object size, alignment, and page support masks using prime-number and random sequences.

## Dependencies
The file depends on GEM internal, LMEM, PM, and region APIs; GT context and engine support; `igt_gem_utils` for GPU stores; mock DRM/GEM/region fixtures; and random/prime helpers. It uses page allocation, scatterlist chaining, and shmem/vmap access.

## Integration Points
The selftests integrate with the i915 selftest runner via `SUBTEST()` tables. They stress `i915_vma_instance()`, `i915_vma_pin()`, PPGTT binding, `obj->mm.page_sizes`, memory-region min-page-size metadata, and engine store-dword paths.

## Risks
The tests are sensitive to platform page-size capabilities, THP availability, LMEM presence, and engine support for MI store dword. Misaligned DMA fake objects intentionally target edge cases where page-size promotion can be incorrect. Live tests can be expensive because they allocate large objects and sweep many placement combinations.

## Test/Build Signals
Build coverage requires the i915 selftest configuration and all included mock helpers. Runtime pass signals are zero returns from mock and live selftest entry points, no page-size mismatch messages from `igt_check_page_sizes()`, no GPU write/readback mismatches, and skipped LMEM/THP paths when hardware or allocation prerequisites are absent.
