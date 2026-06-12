# Research: sources/linux/drivers/gpu/drm/i915/i915_memcpy.h

## Purpose
This header declares i915's accelerated write-combining memory copy helpers and exposes probe macros for callers.

## Important APIs and Data Structures
It declares `i915_memcpy_init_early()`, `i915_memcpy_from_wc()`, and `i915_unaligned_memcpy_from_wc()`. `i915_can_memcpy_from_wc(dst, src, len)` probes both support and alignment by folding the low bits into a dummy call. `i915_has_memcpy_from_wc()` probes only support.

## Control Flow
The macros use the implementation's documented `NULL, NULL, 0` probe behavior and alignment checks. No data is copied by the macros.

## Dependencies
It depends on Linux types and a forward declaration of `struct drm_i915_private`.

## Integration Points
Memory-mapping and object access paths can include this header to choose accelerated WC reads when available, or to use the unaligned variant after checking support.

## Risks
The macros rely on the implementation's exact argument validation behavior. Callers must still honor the unaligned API's valid-read-past-end requirement.

## Test/Build Signals
Build coverage should include callers on supported x86 configurations. Runtime support probing should match the static-key state initialized by `i915_memcpy_init_early()`.
