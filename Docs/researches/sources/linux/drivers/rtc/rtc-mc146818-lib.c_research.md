# Research: sources/linux/drivers/rtc/rtc-mc146818-lib.c

## Purpose
This file provides exported helper functions for MC146818-compatible CMOS RTC access. It is a library, not a complete driver, and supplies safe UIP-avoiding reads, RTC presence checks, and set-time support.

## Important APIs and Data Structures
Exported APIs are `mc146818_avoid_UIP()`, `mc146818_does_rtc_work()`, `mc146818_get_time()`, and `mc146818_set_time()`. `struct mc146818_get_time_callback_param` carries callback state for time reads, control register state, optional ACPI century byte, and optional DECstation real-year handling. Access uses `CMOS_READ`, `CMOS_WRITE`, and global `rtc_lock`.

## Control Flow
`mc146818_avoid_UIP()` repeatedly locks the RTC, reads seconds, checks the UIP bit, optionally invokes a callback while UIP is clear, and revalidates seconds and UIP before returning success. `mc146818_get_time()` uses that helper to read CMOS fields, converts BCD when required, applies ACPI century and platform-specific year adjustments, and normalizes month/year. `mc146818_set_time()` validates the year range, optionally computes ACPI century, converts to BCD if needed, sets the RTC SET bit, handles AMD/Hygon register-A behavior, writes fields, and restores control/frequency registers.

## Dependencies
The library depends on MC146818 CMOS access macros and `rtc_lock`, BCD helpers, delay helpers, exported symbols, and optional ACPI, x86 vendor, and DECstation configuration blocks.

## Integration Points
Other RTC drivers or architecture code call these exported helpers to safely access CMOS RTC hardware. ACPI FADT century support and AMD/Hygon register-A behavior are integration points with platform firmware and CPU/platform quirks.

## Risks
The UIP callback may execute more than once, so callers must keep callbacks idempotent. Timeout behavior returns `-ETIMEDOUT` and zeroes the output time in `get_time`. Year support is bounded by the MC146818 two-digit year plus optional century semantics. The AMD/Hygon path avoids setting `RTC_DIV_RESET2` and instead clears bank select, which is platform-specific.

## Test and Build Signals
Build coverage should include plain, ACPI, x86, and DECstation configurations where applicable. Runtime validation should include UIP timeout behavior, BCD versus binary modes, ACPI century handling, set-time register restore, and behavior on systems where `mc146818_does_rtc_work()` should fail.
