# Research: sources/linux/drivers/gpu/drm/i915/display/intel_de.c

## Purpose

`intel_de.c` implements display-engine MMIO wait helpers and the legacy 8-bit display-engine register accessors declared in `intel_de.h`. Its main role is to provide polling primitives that wait for masked register values using either normal locked reads or fast/unlocked reads, with microsecond or millisecond timeout APIs used throughout display modeset and hardware sequencing code.

## Important APIs and Data Structures

- `__intel_de_wait_for_register()` is the core polling loop. It takes an `intel_display`, register, mask, expected value, timeout in microseconds, a read callback, optional output value pointer, and an atomic/non-atomic polling flag.
- `intel_de_wait_for_register()` layers a fast timeout and a slow timeout over the core helper.
- Public wait APIs are `intel_de_wait_us()`, `intel_de_wait_ms()`, `intel_de_wait_fw_ms()`, `intel_de_wait_fw_us_atomic()`, `intel_de_wait_for_set_us()`, `intel_de_wait_for_clear_us()`, `intel_de_wait_for_set_ms()`, and `intel_de_wait_for_clear_ms()`.
- Legacy byte accessors are `intel_de_read8()` and `intel_de_write8()`.
- The read callback abstraction allows the same wait loop to use `intel_de_read()` or `intel_de_read_fw()`.

## Control Flow

`__intel_de_wait_for_register()` computes an absolute raw-time deadline and then loops until the masked register value equals the requested value or the deadline expires. It uses `udelay()` for atomic polling and `usleep_range()` otherwise. The wait interval starts small and doubles up to a 1000 microsecond cap. If `timeout_us <= 10`, it forces atomic behavior with a 1 microsecond wait interval. The function stores the last observed value in `out_val` when requested and returns `0` or `-ETIMEDOUT`.

`intel_de_wait_for_register()` first tries the fast timeout, if provided, then tries the slow timeout if the fast attempt failed. Millisecond wait APIs use a very short fast phase and then a longer slow phase, while microsecond APIs use only the microsecond timeout.

The normal read wait APIs acquire and release DMC wakelock coverage around the whole polling operation. Firmware/unlocked wait APIs use `intel_de_read_fw()` and do not add the same outer DMC wakelock handling in this file.

`intel_de_read8()` and `intel_de_write8()` warn if used on display version 5 or later or G4X, because their comment says they are only for VGA registers possible on pre-G4X platforms.

## Dependencies

The implementation includes Linux delay facilities, DRM printing/warning support, and `intel_de.h`. Through `intel_de.h`, it depends on display core, DMC wakelock helpers, uncore MMIO accessors, DSB declarations, and uncore tracing.

## Integration Points

- `intel_ddi.c` uses these wait helpers for DDI buffer idle/active waits, FEC live-state waits, ACT-sent waits, D2D enable/disable waits, and DP idle-pattern waits.
- The helpers are general display-engine primitives and are likely shared by other display modules that need register polling with DMC wakelock handling.
- The firmware/unlocked variants integrate with code paths that already hold appropriate locks or need atomic polling.

## Risks

- Calling non-atomic waits in atomic context would be invalid; the helper uses `might_sleep_if(!is_atomic)` but callers still need to choose the right API.
- Firmware/unlocked reads bypass normal serialization; callers must ensure register access is safe.
- Fast-plus-slow timeout behavior means `intel_de_wait_ms()` can take slightly more than the nominal millisecond timeout because of the initial fast phase.
- The function guarantees one read after deadline expiration, so timeout-sensitive callers should account for that final register read.
- DMC wakelock coverage must match the register access path; using firmware variants where DMC wakelock is required could be unsafe.

## Test and Build Signals

- Unit-level behavior can be reasoned from return codes and `out_value` updates, but real validation depends on hardware register polling.
- Build coverage requires `intel_de.h`, uncore helpers, DMC wakelock helpers, and DRM warning macros.
- Runtime signals include `-ETIMEDOUT` returns consumed by callers and warnings from the legacy 8-bit accessors on unsupported platforms.
