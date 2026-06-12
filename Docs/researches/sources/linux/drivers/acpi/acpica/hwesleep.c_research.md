# Research: sources/linux/drivers/acpi/acpica/hwesleep.c

## Purpose
Implements ACPI sleep and wake handling for the extended FADT version 5 sleep-control and sleep-status registers, plus the standard helper for invoking `_SST` and `_WAK`.

## Important APIs/Data Structures
- `acpi_hw_execute_sleep_method`
- `acpi_hw_extended_sleep`
- `acpi_hw_extended_wake_prep`
- `acpi_hw_extended_wake`
- Key globals include `acpi_gbl_FADT.sleep_control`, `acpi_gbl_FADT.sleep_status`, `acpi_gbl_sleep_type_a`, `acpi_gbl_sleep_type_a_s0`, and `acpi_gbl_system_awake_and_running`.

## Control Flow
`acpi_hw_execute_sleep_method` packages a single integer argument and evaluates the named control method, ignoring `AE_NOT_FOUND` but logging other failures. `acpi_hw_extended_sleep` validates the extended registers, clears wake status, marks the system as not running, constructs the sleep-control value from the cached sleep type plus enable bit, optionally flushes CPU caches for S1-S3, notifies the OS with `acpi_os_enter_sleep`, writes the sleep control register, and then polls the sleep-status register until wake status is observed. `acpi_hw_extended_wake_prep` optionally writes the cached S0 sleep type back into the control register. `acpi_hw_extended_wake` invalidates the cached sleep type to enforce ordering, invokes `_SST` and `_WAK`, clears wake status again for firmware compatibility, marks the system awake, and finishes with `_SST(Working)`.

## Dependencies
Includes `accommon.h` and depends on generic read/write helpers (`acpi_read`, `acpi_write`), the OS sleep-entry hook, and control-method evaluation services.

## Integration Points
This file sits at the boundary between ACPICA sleep-state preparation logic and actual hardware transition. It consumes sleep-type values computed elsewhere and invokes standard ACPI control methods expected by firmware/OS coordination.

## Risks
The comments explicitly require interrupts to be disabled for `acpi_hw_extended_sleep`, so using it from the wrong context would be unsafe. Sleep-state transitions also rely on cached global sleep-type values being populated correctly before entry and reset correctly on wake. The polling loop assumes firmware will eventually assert wake status.

## Test/Build Signals
Strong signals include `AE_NOT_EXIST` when the extended registers are absent and exception logging for failed sleep-related methods. Relevant coverage would include successful extended sleep/wake, `AE_CTRL_TERMINATE` from `acpi_os_enter_sleep`, absent `_SST`/`_WAK`, and platforms with or without the S0 sleep-type cache.
