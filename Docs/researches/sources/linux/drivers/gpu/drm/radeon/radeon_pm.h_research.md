# Research: sources/linux/drivers/gpu/drm/radeon/radeon_pm.h

## Purpose

`radeon_pm.h` is the small private header for Radeon power management declarations. In this subset it exposes the ACPI power-management event hook used outside `radeon_pm.c` while hiding the implementation details of legacy PM and DPM policy.

## Important APIs/Data Structures

- The only declared function is `void radeon_pm_acpi_event_handler(struct radeon_device *rdev);`.
- The API accepts a `struct radeon_device *`, relying on the broader Radeon driver state for current PM method, DPM state, power source, and locking.
- The header has a standard include guard, `__RADEON_PM_H__`.

## Control Flow

There is no executable control flow in this header. Including code can call `radeon_pm_acpi_event_handler`, which is implemented in `radeon_pm.c`. The implementation updates DPM AC-power state and BAPM for Aruba when DPM is active, or recomputes the legacy auto profile and clocks when profile PM is active.

## Dependencies

The header assumes `struct radeon_device` is visible or forward-declared by includers before use. It has no direct `#include` dependencies of its own beyond the include guard.

## Integration Points

- ACPI/platform event handling code can include this header to notify the Radeon PM layer about power-source changes.
- `radeon_pm.c` includes this header to keep the implementation consistent with the exported declaration.
- The function declaration links platform power notifications to DPM/profile clock policy.

## Risks

- Because this private header does not include or forward-declare `struct radeon_device`, include ordering matters for any file that uses it.
- The narrow API surface is intentional; adding declarations here expands cross-file coupling to PM internals.
- ACPI event callers must only pass a fully initialized Radeon device with PM state ready for locking and updates.

## Test/Build Signals

- Build signal is primarily successful compilation of files including `radeon_pm.h` with `struct radeon_device` already known.
- Runtime signal for this header's API is that AC/battery changes reach `radeon_pm_acpi_event_handler` without unresolved symbol or prototype mismatches.
