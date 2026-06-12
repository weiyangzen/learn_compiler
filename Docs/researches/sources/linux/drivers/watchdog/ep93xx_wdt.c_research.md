# Research: sources/linux/drivers/watchdog/ep93xx_wdt.c

## Purpose
This file implements the Cirrus Logic EP93xx watchdog driver using the watchdog framework. The hardware watchdog has a short hardware heartbeat, so the driver advertises a 200 ms maximum hardware heartbeat for core-managed keepalives.

## Important APIs/data structures
`struct ep93xx_wdt_priv` contains the MMIO base and embedded watchdog device. Watchdog operations write magic values to the watchdog register for start, stop, and ping. The status register is read at probe to derive bootstatus and diagnostic logging.

## Control flow
Probe allocates state, maps MMIO, reads the watchdog register, sets bootstatus when the reset bit is present, initializes watchdog info/ops and heartbeat limits, applies nowayout and module timeout, stores driver data, registers the watchdog, and logs nCS1 disable state. Start writes `0xaaaa`; stop writes `0xaa55`; ping writes `0x5555`.

## Dependencies
The driver depends on platform resources, MMIO, watchdog core, and module parameter support.

## Integration points
It binds to platform driver name `ep93xx-wdt`. `max_hw_heartbeat_ms = 200` tells watchdog core to keep the hardware refreshed more frequently than user-space timeout intervals.

## Risks
The hardware fires after roughly 250 ms, so the core heartbeat configuration is essential. No OF match table is present in this file; platform registration must come from board/platform code. Timeout setting is advertised but no `.set_timeout` op exists, relying on core behavior and software heartbeat.

## Test/build signals
Build requires EP93xx platform support. Runtime testing should verify magic register writes, bootstatus mapping, core software keepalive under long user timeouts, and platform-device instantiation.
