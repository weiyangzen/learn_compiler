# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sbi.h

## Purpose

`intel_sbi.h` declares the public interface for Intel display sideband interface access.

## Important APIs/data structures

- `enum intel_sbi_destination` selects `SBI_ICLK` or `SBI_MPHY`.
- Lifecycle helpers: `intel_sbi_init()` and `intel_sbi_fini()`.
- Serialization helpers: `intel_sbi_lock()` and `intel_sbi_unlock()`.
- Access helpers: `intel_sbi_read()` and `intel_sbi_write()`.

## Control flow

This header has no executable flow. The intended sequence is initialize the SBI mutex, lock around one or more sideband reads/writes, unlock, and destroy the mutex at teardown.

## Dependencies

- Includes `<linux/types.h>` for integer types.
- Forward-declares `struct intel_display`.

## Integration points

- Clock, PHY, or platform setup code can include this header to access SBI registers without depending on MMIO command details.
- The destination enum is shared with register transaction code in `intel_sbi.c`.

## Risks

- The read/write API does not return errors, so users that need robust failure handling would need an API extension.
- Callers must follow the lock contract even though the header does not enforce it at compile time.

## Test/build signals

- Header changes should compile all SBI users.
- Lockdep/runtime validation should confirm calls are made under the SBI lock and no timeout logs appear.
