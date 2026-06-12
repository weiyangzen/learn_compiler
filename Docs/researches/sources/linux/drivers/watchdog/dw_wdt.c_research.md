# Research: sources/linux/drivers/watchdog/dw_wdt.c

## Purpose
This file implements the Synopsys DesignWare watchdog. It supports fixed or device-tree-provided timeout periods, optional pretimeout IRQ mode, restart, reset-control-assisted stop, suspend/resume, and optional debugfs register exposure.

## Important APIs/data structures
`struct dw_wdt` holds MMIO registers, timer/APB clocks, computed rate, response mode, sorted timeout table, embedded watchdog device, optional reset control, saved PM registers, and debugfs state. `struct dw_wdt_timeout` stores TOP value plus seconds/milliseconds. `dw_wdt_ops` provides start, stop, ping, set_timeout, set_pretimeout, get_timeleft, and restart.

## Control flow
Probe maps registers, enables clocks, gets optional reset, sets reset response mode, optionally requests a pretimeout IRQ, deasserts reset, builds the timeout table from fixed TOPs or `snps,watchdog-tops`, initializes watchdog core bounds, imports running hardware state or programs a default timeout, registers the watchdog, and creates debugfs entries. Start programs timeout, pings, and enables the watchdog. Stop asserts/deasserts reset if available or marks hardware running if it cannot truly stop. Pretimeout toggles IRQ response mode. Restart sets the minimum timeout in reset mode and arms/kicks the watchdog.

## Dependencies
The driver depends on platform resources, OF, common clock framework, reset controls, IRQs, watchdog core, debugfs when enabled, and MMIO accessors.

## Integration points
It binds to `snps,dw-wdt` as `dw_wdt`. `max_hw_heartbeat_ms` allows watchdog core to maintain long user timeouts beyond hardware TOP limits. Optional IRQ presence changes the advertised watchdog info to include `WDIOF_PRETIMEOUT`.

## Risks
DesignWare watchdogs often cannot stop without reset control; the stop path preserves `WDOG_HW_RUNNING` when no reset exists. Timeout sorting and rounding are sensitive to clock rate and TOP table validity. IRQ status is intentionally not cleared in the handler, relying on later pings.

## Test/build signals
Build should cover debugfs on/off, OF on/off, clock and reset APIs. Runtime validation should test fixed and custom TOPs, already-running import, pretimeout IRQ notifications, stop with and without reset, suspend/resume save/restore, restart, and long timeout software keepalive behavior.
