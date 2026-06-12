# Research: sources/linux/drivers/watchdog/rt2880_wdt.c

## Purpose
This driver supports the built-in watchdog timer on Ralink RT288x/RT3xxx/MT76xx-style platforms. It uses timer 1 in watchdog mode and integrates with the watchdog core.

## Important APIs/Data Structures
- `struct rt2880_wdt_data` stores MMIO base, prescaled frequency, clock, optional reset control, and embedded watchdog device.
- Timer registers `TMR1LOAD` and `TMR1CTL` hold reload count and mode/enable/prescale bits.
- `rt288x_wdt_ping()` reloads the timer using `timeout * freq`.
- `rt288x_wdt_bootcause()` reads SoC reset status via `rt_sysc_r32()`.

## Control Flow
Probe allocates state, maps timer registers, gets the clock, optionally deasserts reset, computes watchdog tick frequency after a fixed 65536 prescaler, initializes min/max timeout and bootstatus, applies firmware/default timeout with `watchdog_init_timeout()`, sets nowayout, and registers the device. Start configures timer 1 into watchdog mode with prescale 65536, pings, and sets enable. Stop pings then clears enable. Set-timeout stores the new timeout and reloads.

## Dependencies
- Ralink architecture register helper `asm/mach-ralink/ralink_regs.h` for reset status.
- Platform MMIO resource, clock, and optional reset controller.
- OF compatible `ralink,rt2880-wdt`.
- Watchdog core.

## Integration Points
The driver registers a watchdog-core device, stops on reboot, and reports `WDIOF_CARDRESET` when the SoC reset status indicates WDT reset. It relies on the common watchdog userspace ABI through core.

## Risks
- `freq = clk_get_rate(clk) / 65536`; a very low or incorrect clock could make max timeout invalid or cause divide issues later.
- Optional reset deassert failure is ignored if the reset control itself exists and `reset_control_deassert()` fails; the code does not check that return value.
- Timeout programming uses a 16-bit load maximum for `max_timeout`, so high clock rates reduce allowed timeout.
- Bootcause depends on global sysc access outside the driver MMIO resource.

## Test/Build Signals
Build requires Ralink platform headers, clk/reset frameworks, OF/platform support, and watchdog core. Runtime tests should verify timer mode bits, prescaler behavior, timeout limit calculation, reset deassert behavior, bootstatus after WDT reset, and stop-on-reboot.
