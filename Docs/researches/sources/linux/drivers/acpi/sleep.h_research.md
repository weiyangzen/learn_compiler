# Research: sources/linux/drivers/acpi/sleep.h

## Purpose
Defines the small shared interface for ACPI sleep and wakeup support used across the ACPI driver directory. It centralizes declarations for wake-device control, scan-time wake lists, and s2idle helpers.

## Important APIs/data structures
- External wake-device functions:
  - `acpi_enable_wakeup_devices()`
  - `acpi_disable_wakeup_devices()`
  - `acpi_check_wakeup_handlers()`
  - `acpi_resume_power_resources()`
- External shared state:
  - `acpi_wakeup_device_list`
  - `acpi_device_lock`
- `acpi_set_waking_vector()` inline helper wrapping `acpi_set_firmware_waking_vector()`.
- s2idle declarations:
  - `acpi_s2idle_begin()`
  - `acpi_s2idle_prepare()`
  - `acpi_s2idle_wake()`
  - `acpi_s2idle_restore()`
  - `acpi_s2idle_end()`
  - `acpi_s2idle_setup()`
- `acpi_sleep_default_s3` declaration with a non-sleep-config fallback macro.

## Control flow
- No runtime control flow of its own.
- The inline `acpi_set_waking_vector()` is the only executable content, translating a 32-bit wakeup address into the ACPICA firmware-waking-vector API.

## Dependencies
- Depends on ACPICA types such as `acpi_status` and `acpi_physical_address`.
- Closely coupled to `sleep.c` and `scan.c`, which consume the shared declarations and state.

## Integration points
- Used by other ACPI source files to manipulate wake-device state without importing full sleep implementation details.
- Exposes `acpi_device_lock` and `acpi_wakeup_device_list` to code that coordinates wake-capable devices discovered during scanning.

## Risks
- The header intentionally leaks a few global synchronization/data objects, which increases cross-file coupling.
- `acpi_set_waking_vector()` is fixed to the 32-bit waking-vector variant here; architecture-specific overrides must happen outside this header.

## Test/build signals
- Build signal: compile issues here generally reflect mismatched declarations across ACPI sleep-related files.
- Runtime signal: indirect only through users such as `sleep.c` and scan/wakeup-management code.
