# Research: sources/linux/drivers/watchdog/s32g_wdt.c

## Purpose
This watchdog-core driver supports the NXP S32G SWT watchdog. It programs timeout/count registers, uses the fixed two-word service sequence, supports optional early enable, and exposes time-left information.

## Important APIs/Data Structures
- `struct s32g_wdt_device` stores counter clock rate, MMIO base, and embedded watchdog device.
- Control bits configure service mode, stop/debug behavior, and enable state.
- `s32g_wdt_ping()` writes the fixed service sequence `0xA602`, `0xB480`.
- `s32g_wdt_set_timeout()` writes the timeout count and pings to reload.
- `s32g_wdt_get_timeleft()` temporarily stops the watchdog to read the counter output register.

## Control Flow
Probe maps MMIO, gets the `counter` clock, computes min/max timeout from clock rate and 32-bit counter size, initializes timeout from module parameter/DT, sets nowayout and stop-on-unregister, calls `s32g_wdt_init()` to set timeout/control bits, optionally starts the watchdog if `early_enable` is true, and registers. Start and stop toggle the enable bit. Timeout changes write `timeout * rate` to the timeout register and service the watchdog. Time-left stops the watchdog if running, reads counter output, restarts if needed, and divides by clock rate.

## Dependencies
- OF compatible `nxp,s32g2-swt`.
- MMIO resource and clock named `counter`.
- Watchdog core and module parameters `nowayout`, `timeout_param`, `early_enable`.

## Integration Points
The driver registers a watchdog-core device and advertises keepalive, set-timeout, magic close, and timeout/timeleft ioctl-related flags. It can mark `WDOG_HW_RUNNING` during probe when early enable is requested.

## Risks
- Reading time-left stops and restarts the watchdog, which can perturb hardware state and interacts with nowayout semantics at the register level.
- The info `options` includes ioctl command constants (`WDIOC_GETTIMEOUT`, `WDIOC_GETTIMELEFT`) rather than only `WDIOF_*` flags, which is unusual.
- Timeout zero is allowed because hardware clamps small counts; userspace semantics around zero require care.
- Maximum timeout can be short at high counter clock rates.

## Test/Build Signals
Build requires clk, MMIO, OF/platform, and watchdog core. Runtime tests should validate service sequence, timeout count programming, early enable, nowayout, get_timeleft side effects, and behavior at high clock rates.
