# Research: sources/linux/drivers/watchdog/sbsa_gwdt.c

## Purpose
This driver supports ARM SBSA Generic Watchdogs. The hardware has two stages: WS0 interrupt and WS1 reset. The driver can operate in single-stage reset mode or two-stage panic-then-reset mode based on the `action` module parameter.

## Important APIs/Data Structures
- `struct sbsa_gwdt` embeds `watchdog_device`, stores system counter frequency, architecture version, MediaTek WS0 workaround flag, and refresh/control frame bases.
- `sbsa_gwdt_reg_read/write()` handle 32-bit WOR for version 0 and 48-bit WOR for version 1.
- `sbsa_gwdt_set_timeout()` writes WOR differently for single-stage versus two-stage mode and applies the WS0 race workaround.
- `sbsa_gwdt_get_timeleft()` combines WCV, system counter, and possibly WOR in single-stage mode.
- `sbsa_gwdt_interrupt()` panics on WS0 when two-stage action is enabled.

## Control Flow
Probe maps control and refresh frames, gets the system counter frequency from the ARM arch timer, initializes watchdog metadata, reads implementation/version from IIDR, computes maximum heartbeat, applies the MediaTek action=0 minimum-timeout workaround, reads WCS for bootstatus and running state, requests the WS0 IRQ if action=panic, doubles max timeout for single-stage mode, initializes timeout, writes WOR through `set_timeout()` which also refreshes if enabled, stops on reboot, and registers. Start writes WCS enable, stop clears WCS, ping writes WRR.

## Dependencies
- OF compatible `arm,sbsa-gwdt` or platform ID `sbsa-gwdt`.
- Two MMIO resources: control frame and refresh frame.
- ARM arch timer counter/frequency APIs.
- Optional WS0 IRQ for panic mode.
- Watchdog core and PM sleep hooks.

## Integration Points
The driver registers with watchdog core, reports card reset from WCS WS1, supports get-timeleft, and handles suspend/resume by stopping/starting if hardware-running. It can fall back from two-stage to single-stage mode if IRQ acquisition fails.

## Risks
- Global module parameter `action` is mutated on IRQ acquisition failure, affecting behavior for any later instance.
- Single-stage mode programs WOR to half the requested timeout and relies on WS0 being ignored; this has a known MediaTek race workaround that changes heartbeat scheduling.
- Time-left math depends on synchronized system counter and WCV reads.
- Version detection determines register width; wrong IIDR behavior can truncate WOR.

## Test/Build Signals
Build requires ARM arch timer support, MMIO, IRQ, OF/platform, and watchdog core. Runtime tests should cover action=0 and action=1 modes, WS0 interrupt panic path, WS1 bootstatus, v0/v1 WOR width, MediaTek workaround min timeout, suspend/resume, and stop-on-reboot.
