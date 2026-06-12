# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sbi.c

## Purpose

`intel_sbi.c` implements locked read/write access to the LPT/WPT IOSF sideband interface used by i915 display code. It serializes access through `display->sbi.lock`, programs indirect SBI address/data/control registers, waits for readiness/completion, and reports sideband transaction failures.

## Important APIs/data structures

- Public APIs: `intel_sbi_init()`, `intel_sbi_fini()`, `intel_sbi_lock()`, `intel_sbi_unlock()`, `intel_sbi_read()`, and `intel_sbi_write()`.
- Internal helper `intel_sbi_rw()` performs the actual transaction.
- `enum intel_sbi_destination` selects `SBI_ICLK` or `SBI_MPHY`.
- Register macros from `intel_sbi_regs.h` include `SBI_ADDR`, `SBI_DATA`, `SBI_CTL_STAT`, destination fields, operation fields, status fields, and failure response bits.

## Control flow

Callers initialize the mutex with `intel_sbi_init()` and must hold the SBI lock around read/write operations. `intel_sbi_rw()` first waits for the interface to become ready, writes the target register to `SBI_ADDR`, writes outgoing data for writes or zero for reads, composes a command based on destination and read/write direction, sets busy status, waits for completion, checks `SBI_RESPONSE_FAIL`, and returns data for reads.

`intel_sbi_read()` initializes a zero result, calls `intel_sbi_rw()` in read mode, and returns the result even if the helper logs an error. `intel_sbi_write()` calls the helper in write mode and does not propagate errors to callers.

## Dependencies

- DRM logging for error messages.
- `intel_de.h` firmware-safe display register access and wait helpers.
- `intel_display_core.h` for `struct intel_display` and the `display->sbi.lock` field.
- `intel_sbi.h` and `intel_sbi_regs.h` for public types and register definitions.

## Integration points

- Display clock or PHY code that needs ICLK/MPHY sideband access uses this helper after taking the SBI lock.
- Initialization/fini pair is tied to display device lifetime.

## Risks

- The core helper asserts the lock is held; missing lock usage will trip lockdep and can race indirect register accesses.
- Public read/write helpers discard error codes, so callers cannot distinguish a real zero read from a failed transaction except through logs.
- Destination/opcode mapping is compact and platform-specific; changing it can break sideband access.

## Test/build signals

- Build coverage should compile callers with lock/unlock and destination enum usage.
- Runtime signals include absence of SBI timeout/failure logs and correct programming of clock/MPHY features that depend on SBI registers.
