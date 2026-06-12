# Research: sources/linux/drivers/gpu/drm/i915/i915_memcpy.c

## Purpose
This file implements accelerated copies from write-combining memory using SSE4.1 `movntdqa` instructions when the CPU and environment support them.

## Important APIs and Data Structures
The public functions are `i915_memcpy_from_wc()`, `i915_unaligned_memcpy_from_wc()`, and `i915_memcpy_init_early()`. The static key `has_movntdqa` gates use of the accelerated path. Internal helpers `__memcpy_ntdqa()` and `__memcpy_ntdqu()` run inline assembly inside `kernel_fpu_begin()`/`kernel_fpu_end()`.

## Control Flow
`i915_memcpy_init_early()` enables the static key if SSE4.1 is present and the CPU is not running under a hypervisor. `i915_memcpy_from_wc()` rejects unaligned source, destination, or length; otherwise it copies 16-byte chunks through aligned SSE stores when enabled. `i915_unaligned_memcpy_from_wc()` first copies a prefix until the source is 16-byte aligned, then uses unaligned stores and rounds the remaining length up to 16-byte reads.

## Dependencies
The file depends on x86 CPU feature detection, kernel FPU APIs, static branches, kernel memcpy, and low-level assembly instructions.

## Integration Points
Callers can probe support by calling `i915_memcpy_from_wc(NULL, NULL, 0)` or the header macros. It is used by i915 paths that read from WC mappings and benefit from non-temporal loads.

## Risks
Alignment preconditions are strict for the aligned API. The unaligned API may read up to 15 bytes beyond the requested length, so callers must guarantee that memory is valid. FPU usage in kernel context must remain bracketed. Hypervisor emulation gaps intentionally disable the optimization.

## Test/Build Signals
Build is architecture-sensitive because of inline x86 assembly and FPU APIs. Runtime validation should compare copied data against normal memcpy for aligned and unaligned cases and verify fallback behavior on CPUs or guests without SSE4.1 support.
