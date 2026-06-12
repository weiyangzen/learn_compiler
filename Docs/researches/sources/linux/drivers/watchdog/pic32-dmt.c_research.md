# Research: sources/linux/drivers/watchdog/pic32-dmt.c

## Purpose
This file implements watchdog-core support for the Microchip PIC32 Deadman Timer. It enables/disables the DMT, performs the required two-step keepalive sequence inside the open window, derives timeout from hardware registers, and reports reset cause.

## Important APIs/data structures
`struct pic32_dmt` stores MMIO registers and clock. Helpers `dmt_enable()`, `dmt_disable()`, `dmt_bad_status()`, and `dmt_keepalive()` encapsulate hardware sequencing. A static `watchdog_device pic32_dmt_wdd` uses `pic32_dmt_fops` for start, stop, and ping.

## Control flow
Probe allocates private state, maps the DMT registers, enables the clock, reads the timeout from `DMTPSCNT_REG / clk_rate`, reads and clears reset status from the PIC32 reset controller, forces nowayout from `WATCHDOG_NOWAYOUT`, attaches drvdata, registers the watchdog, and stores the watchdog as platform data. Start sets the ON bit and immediately keepalives. Ping performs the pre-clear key, waits up to a fixed loop count for `DMTSTAT_WINOPN`, writes the second key, and checks bad/event status. Stop clears the ON bit and executes a `nop()` before further register access.

## Dependencies
The driver depends on PIC32 platform register helpers/macros, platform MMIO resources, clock framework, watchdog core, and direct mapping of `PIC32_BASE_RESET` for bootstatus.

## Integration points
It binds `microchip,pic32mzda-dmt` through OF. The watchdog is registered with the core but has fixed hardware timeout and no set-timeout callback.

## Risks
The static watchdog device means the driver is effectively single-instance. Keepalive uses a bounded busy wait but does not explicitly fail on the window never opening unless bad status is later set. Reset-controller access uses a raw `ioremap()` instead of a managed resource.

## Test/build signals
Build requires PIC32 platform headers, clock APIs, and watchdog core. Runtime tests should verify timeout derivation, reset cause reporting and clearing, start/ping key sequence timing, behavior when bad status bits are set, and nowayout policy.
