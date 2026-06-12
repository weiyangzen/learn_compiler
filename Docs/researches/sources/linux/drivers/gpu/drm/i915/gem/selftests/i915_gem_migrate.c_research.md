# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_migrate.c

## Purpose
This live selftest validates GEM object migration between system memory and local memory. It covers creation-time migration, repeated page migration, fallback behavior when GPU or allocation paths fail, and asynchronous migration while VMAs are bound behind a running spinner.

## Important APIs/Data Structures
Important routines are `igt_fill_check_buffer()`, `igt_create_migrate()`, `lmem_pages_migrate_one()`, `__igt_lmem_pages_migrate()`, `igt_lmem_pages_failsafe_migrate()`, `igt_async_migrate()`, and `igt_lmem_async_migrate()`. The tests use `i915_gem_ww_ctx`, `i915_deps`, `igt_spinner`, `ttm_operation_ctx`, `dma_fence`, and `intel_migrate_clear()`.

## Control Flow
`i915_gem_migrate_live_selftests()` skips systems without LMEM and dispatches through `intel_gt_live_subtests()`. Creation tests allocate in one region, fill data, migrate to another region, pin pages, verify region eligibility changes, wait for migration, and check data. Page migration tests create LMEM objects, optionally bind a VMA, clear/fill data, migrate back and forth several times, then wait and validate. Failure-mode tests toggle simulated GPU, allocation, and memcpy-ban flags and reset wedged GTs when expected. Async tests use a non-preemptible spinner dependency to ensure migration unbinds do not block incorrectly.

## Dependencies
The file depends on GT migration, GEM TTM move support, memory-region IDs, dependency tracking, reset helpers, spinners, dma-resv fences, runtime PM, and PPGTT creation.

## Integration Points
It integrates with object placement policy, `i915_gem_object_migrate()`, asynchronous VMA unbind, migration fences, TTM fallback paths, and GT reset recovery.

## Risks
The tests are LMEM-specific and intentionally manipulate failure modes, so cleanup must restore global migration settings. Async paths can deadlock if unbind unexpectedly blocks behind the spinner; hangcheck termination is treated as a failure signal. Expected wedging behavior is sensitive to reset semantics.

## Test/Build Signals
Build signals include TTM migration, reset, and spinner APIs. Runtime pass signals are successful live subtests on LMEM platforms, preserved buffer contents after migrations, expected `-EIO` under banned fallback plus GPU failure, correct GT wedge/reset observations, and no spinner hangcheck termination during normal async migration.
