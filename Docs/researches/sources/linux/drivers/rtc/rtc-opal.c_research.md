# Research: sources/linux/drivers/rtc/rtc-opal.c

## Purpose
This driver exposes IBM OPAL firmware RTC services on Power systems. It supports BCD firmware time reads/writes and Timed Power-On (TPO) alarms.

## Important APIs/Data Structures
- `opal_to_tm()` and `tm_to_opal()` convert between OPAL BCD date/time words and `struct rtc_time`.
- `opal_rtc_ops` provides read/set time, read/set alarm, and alarm IRQ enable.
- OPAL calls used include `opal_rtc_read()`, `opal_rtc_write()`, `opal_tpo_read()`, `opal_tpo_write()`, async token APIs, and event polling.
- The platform driver is only registered when firmware advertises `FW_FEATURE_OPAL`.

## Control Flow
Initialization checks OPAL firmware support, then registers a platform driver. Probe allocates an RTC, enables alarm/wakeup capability only when device-tree properties indicate `wakeup-source` or legacy `has-tpo`, sets range 0000-9999, clears update-interrupt support, and registers. Time read/write loops handle `OPAL_BUSY` and `OPAL_BUSY_EVENT`, polling events or sleeping, and retry hardware/internal errors up to 10 times. TPO alarm read/write uses OPAL async tokens and waits for async completion. Alarm IRQ enable only handles explicit disable, because nonzero TPO values enable the firmware alarm.

## Dependencies
The driver depends on PowerPC OPAL firmware APIs, OF/platform matching, BCD helpers, RTC core APIs, and firmware feature probing.

## Integration Points
Compatible string is `ibm,opal-rtc`; platform ID is `opal-rtc`. TPO alarm support is conditional on device-tree wake/TPO properties. The driver does not request Linux IRQs directly; it delegates alarm semantics to OPAL.

## Risks
OPAL errors are generally collapsed to `-EIO`, so detailed firmware failure information is lost. TPO only uses hour and minute fields from the encoded time. `opal_get_tpo_time()` returns `-ENOENT` if no alarm is set, which callers must tolerate. There is no update interrupt support.

## Test/Build Signals
Build on an OPAL-capable Power configuration. Runtime tests should verify driver absence without `FW_FEATURE_OPAL`, normal time read/write, busy-event retry behavior, TPO set/read/disable, and feature clearing when the device tree lacks wake/TPO properties.
