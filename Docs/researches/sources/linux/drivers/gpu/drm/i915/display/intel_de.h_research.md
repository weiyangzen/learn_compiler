# Research: sources/linux/drivers/gpu/drm/i915/display/intel_de.h

## Purpose

`intel_de.h` defines display-engine MMIO accessor helpers for the i915 display code. It wraps uncore register access with display-specific DMC wakelock handling, exposes polling wait APIs implemented in `intel_de.c`, provides firmware/unlocked access variants, and supports optional DSB-backed writes.

## Important APIs and Data Structures

- `__to_uncore()` converts `struct intel_display *` to `struct intel_uncore *` through `display->drm`.
- Normal accessors: `intel_de_read()`, `intel_de_read64_2x32()`, `intel_de_posting_read()`, `intel_de_write()`, and `intel_de_rmw()`. These acquire and release DMC wakelock coverage around uncore operations.
- Legacy byte accessors declared here are `intel_de_read8()` and `intel_de_write8()`, implemented in `intel_de.c`.
- Wait APIs declared here include microsecond, millisecond, firmware-read, atomic firmware-read, set-bit, and clear-bit variants.
- Firmware/unlocked accessors: `intel_de_read_fw()`, `intel_de_write_fw()`, and `intel_de_rmw_fw()`.
- Notrace accessors: `intel_de_read_notrace()` and `intel_de_write_notrace()`.
- `intel_de_write_dsb()` writes through an `intel_dsb` command buffer when provided, otherwise falls back to `intel_de_write_fw()`.

## Control Flow

Most helpers are inline wrappers. Normal read/write/RMW paths acquire a DMC wakelock for the target register, perform the uncore access, then release the wakelock. `intel_de_read64_2x32()` acquires wakelocks for both lower and upper registers before the 64-bit read and releases them in reverse order.

Firmware accessors intentionally skip normal locking and DMC wakelock management. They add explicit trace calls for read/write firmware operations. `intel_de_rmw_fw()` composes the RMW out of `intel_de_read_fw()` and `intel_de_write_fw()`.

`intel_de_write_dsb()` chooses between DSB command emission and immediate firmware write based on whether a DSB pointer is supplied.

## Dependencies

The header includes `intel_display_core.h`, `intel_dmc_wl.h`, `intel_dsb.h`, `intel_uncore.h`, and `intel_uncore_trace.h`. It depends on `i915_reg_t`, `struct intel_display`, `struct intel_dsb`, uncore MMIO primitives, tracing hooks, and DMC wakelock helpers.

## Integration Points

- `intel_de.c` implements the declared wait functions and byte accessors.
- `intel_ddi.c` relies on these helpers for nearly all register reads, writes, read-modify-writes, posting reads, and timeout waits.
- Any display code that needs DMC-safe MMIO access should use these wrappers instead of raw uncore access.
- DSB-enabled programming paths can share call sites with non-DSB paths through `intel_de_write_dsb()`.

## Risks

- Firmware/unlocked accessors are explicitly marked as requiring careful use; concurrent access to the same cacheline can be unsafe on some architectures.
- Skipping DMC wakelock management in firmware/notrace paths means callers must know the power context is valid.
- Inline wrappers make misuse easy to compile; correctness depends on callers selecting locked, firmware, notrace, or DSB variants intentionally.
- RMW helpers are only as safe as the underlying serialization. Firmware RMW is not atomic with respect to other MMIO writers unless external locking exists.

## Test and Build Signals

- Build coverage should verify all included helper headers are available and that inline wrappers match uncore function signatures.
- Runtime validation is indirect: display bring-up, modeset, hotplug, and DDI operations should not hit register access warnings or timeouts caused by missing wakelock coverage.
- Trace output from firmware read/write helpers can confirm expected unlocked MMIO paths when debugging.
