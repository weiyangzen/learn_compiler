# Research: sources/linux/drivers/watchdog/rti_wdt.c

## Purpose
This driver supports the Texas Instruments K3 RTI watchdog module. The hardware is windowed-only and can be already running before Linux, so the driver reconstructs heartbeat state, supports reserved-memory reset-cause reporting, and operates as a nowayout watchdog.

## Important APIs/Data Structures
- `struct rti_wdt_device` stores MMIO base, source clock frequency, and embedded watchdog device.
- Register definitions cover preload, status, key sequence, down counter, reaction control, and window-size control.
- `rti_wdt_start()` programs preload, NMI reaction, 50 percent open window, and enable key.
- `rti_wdt_ping()` writes the two-key service sequence.
- `rti_wdt_setup_hw_hb()` derives `min_hw_heartbeat_ms` from the hardware window size.
- Reserved-memory magic numbers encode watchdog reset cause.

## Control Flow
Probe gets the clock rate, enables runtime PM, initializes watchdog fields and nowayout/restart priority, maps MMIO, and checks whether the watchdog is already enabled. If already running, it marks hardware-running, derives preset heartbeat and last-ping timing from preload/counter registers, and computes the required minimum heartbeat from window size. It then optionally maps reserved memory, reads and clears reset-cause magic, initializes the timeout from the `heartbeat` module parameter, registers the watchdog, records last hardware keepalive if known, and runtime-suspends when hardware was not running. Start resumes the device, computes preload from timeout/frequency, sets a conservative min heartbeat, configures NMI and 50 percent window, and enables. Ping writes the service sequence.

## Dependencies
- OF compatible `ti,j7-rti-wdt`.
- Clock framework, runtime PM, MMIO platform resource.
- Optional reserved memory region for PON reason reporting.
- Watchdog core.

## Integration Points
The driver integrates with watchdog core as a nowayout watchdog and sets restart priority 128. It uses `watchdog_set_last_hw_keepalive()` to synchronize watchdog core scheduling when firmware left the WDT running. Reserved memory is used to translate firmware/bootloader PON reason into `WDIOF_CARDRESET`.

## Risks
- The hardware is windowed; pinging too early can be invalid, so `min_hw_heartbeat_ms` must match the configured window.
- The `heartbeat` module parameter is global and may be overridden when a running hardware watchdog has a different preload.
- Reserved memory is cleared after reading; incorrect memory-region binding can erase unrelated data.
- Runtime PM must remain active while hardware is running; remove and error paths manage this carefully.

## Test/Build Signals
Build requires TI platform support, clk, runtime PM, reserved-memory helpers, and watchdog core. Runtime tests should cover cold probe, bootloader-enabled probe, window-size variants, reserved-memory reset-cause detection/clearing, last keepalive synchronization, and runtime PM transitions.
