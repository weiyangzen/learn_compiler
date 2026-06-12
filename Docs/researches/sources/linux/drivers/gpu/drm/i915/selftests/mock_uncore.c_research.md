# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_uncore.c

## Purpose
This file initializes a no-op i915 uncore object for mock-device selftests. It provides register access function tables that discard writes and return zero for reads.

## Important APIs/data structures
Macros `__nop_write()` and `__nop_read()` generate width-specific no-op accessors for 8/16/32/64-bit operations. `mock_uncore_init()` sets `uncore->i915`, assigns the device pointer, and fills `uncore->funcs.mmio_read*` and `mmio_write*` callbacks.

## Control flow
Mock device setup calls `mock_uncore_init()` after early GT/GEM initialization. Later uncore callers can invoke MMIO helpers without dereferencing missing hardware mappings.

## Dependencies
The file depends on `mock_uncore.h`, `i915_drv.h`, and `intel_uncore.h`.

## Integration points
`mock_gem_device.c` uses this to make the fake i915 device safe for code paths that require uncore accessors.

## Risks
All reads returning zero can mask logic that depends on register values. Tests using this uncore validate control flow, not hardware register behavior.

## Test/build signals
Runtime signal is successful execution of mock-device tests without MMIO faults. Tests expecting non-zero registers must provide their own behavior instead.
