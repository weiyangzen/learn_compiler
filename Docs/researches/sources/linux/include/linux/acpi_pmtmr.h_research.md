# Research: sources/linux/include/linux/acpi_pmtmr.h

## Purpose
This header defines access to the ACPI PM timer clocksource, including early reads and optional suspend/resume callbacks.

## Important APIs/Data Structures
Constants define PM timer ticks per second, 24-bit mask, and overrun bit. Enabled x86 PM timer builds expose `acpi_pm_read_verified()`, `pmtmr_ioport`, `acpi_pm_read_early()`, and callback registration/unregistration.

## Control Flow
Early readers return zero until the PM timer I/O port is known. Once available, reads are verified and masked to 24 bits. Callback APIs let code observe suspend and resume events. Disabled builds return zero for early reads.

## Dependencies
It depends on clocksource masks, x86 PM timer config, I/O port setup, and callback implementation outside this header.

## Integration Points
Clocksource calibration, early boot timing, and suspend/resume coordination use this interface.

## Risks
The PM timer is 24-bit and wraps. Callers must handle zero early values and wraparound. Callback lifetime must match registration state.

## Test/Build Signals
Signals include x86 PM timer enabled/disabled builds, early boot timing sanity, clocksource registration, and suspend/resume callback invocation.
