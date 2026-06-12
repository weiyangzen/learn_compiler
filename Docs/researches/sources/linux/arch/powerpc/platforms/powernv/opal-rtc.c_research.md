# Research: sources/linux/arch/powerpc/platforms/powernv/opal-rtc.c

## Purpose
`opal-rtc.c` provides early boot-time access to the OPAL real-time clock and ensures an `opal-rtc` platform device exists for the runtime RTC driver.

## Important APIs/Data Structures
- `opal_to_tm()`: converts OPAL BCD-encoded date/time fields into `struct rtc_time`.
- `opal_get_boot_time()`: polls `opal_rtc_read()` until not busy, converts the result, and returns a `time64_t`.
- `opal_time_init()`: creates a platform device from `/ibm,opal/rtc` or falls back to a synthetic device when only tokens are present.

## Control Flow
- `opal_get_boot_time()` is an early helper: verify `OPAL_RTC_READ`, spin on busy/busy-event responses with `mdelay()`, poll events if required, convert the returned BCD fields, and return seconds since epoch.
- `opal_time_init()` runs at `machine_subsys_initcall`, preferring a DT-backed platform device but accepting a token-only fallback using `platform_device_register_simple("opal-rtc", ...)`.

## Dependencies
- OPAL RTC and TPO tokens.
- Linux RTC conversion helpers, OF platform-device creation, delay helpers.

## Integration Points
- The boot-time clock can seed timekeeping before the full driver stack is up.
- The runtime `opal-rtc` driver binds to the platform device created here.

## Risks
- Busy polling is synchronous and early-boot oriented.
- Conversion assumes OPAL BCD formatting remains stable.
- If the DT node is absent and tokens are missing, the platform device is never created.

## Test/Build Signals
- Registered by `machine_subsys_initcall(powernv, opal_time_init)`.
- A healthy system either has `/ibm,opal/rtc` or exposes `OPAL_RTC_READ`/`OPAL_READ_TPO` tokens so the `opal-rtc` device appears.
