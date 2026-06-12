# Research: sources/linux/drivers/watchdog/xilinx_wwdt.c

## Purpose
`xilinx_wwdt.c` implements the Xilinx Versal window watchdog driver. It programs closed and open watchdog windows from the device clock and registers a nowayout watchdog device.

## Important APIs/data structures
`struct xwwdt_device` holds the MMIO base, spinlock, embedded `watchdog_device`, clock frequency, closed-window percentage, and tick counts for closed/open windows. Register offsets and masks define master write control, enable/status, first-window, and second-window registers. Watchdog ops are start and ping.

## Control flow
Probe allocates state, maps MMIO, enables and reads the clock, validates clock rate, initializes timeout limits and `max_hw_heartbeat_ms`, picks closed-window percentage from module parameter or default, initializes timeout, computes closed/open tick counts and min/max heartbeat constraints, sets nowayout, and registers the watchdog. Start enables writes, disables the watchdog while programming, writes window counts, then enables the watchdog. Ping enables write access and sets the restart/kick bit.

## Dependencies
It depends on platform device probing, device tree match `xlnx,versal-wwdt`, MMIO accessors, clock framework, 64-bit division helpers, and watchdog core.

## Integration points
The watchdog core uses `min_hw_heartbeat_ms` and `max_hw_heartbeat_ms` to respect windowed ping timing. Device tree supplies the hardware node and clock. Userspace controls timeout through the generic watchdog interface, but stop is intentionally absent and nowayout is forced.

## Risks
Windowed watchdogs can reset the system if pinged during the closed window; computed `min_hw_heartbeat_ms` must match programmed closed-window ticks. Very long requested timeouts trigger a mode that relies only on the open window and adjusts heartbeat limits. Timeout/open/closed count calculations use 64-bit arithmetic but write 32-bit registers, so bounds must remain correct. No stop operation exists.

## Test/build signals
Build requires OF platform, clock, MMIO, and watchdog core support. Runtime tests should validate clock-rate rejection, default and module timeout selection, closed-window percent clamping, min/max heartbeat values, start register sequence, keepalive timing through the watchdog core, and forced nowayout behavior.
