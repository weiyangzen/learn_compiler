# Research: sources/linux/drivers/soundwire/intel_bus_common.c

## Purpose
`intel_bus_common.c` contains Intel bus-management routines shared by Intel SoundWire hardware generations. It sequences Cadence soft reset, initialization, config update, interrupt enablement, clock restart/stop, delayed enumeration, link power-down, wake enablement, and multi-link bank-switch synchronization.

## Important APIs and Data Structures
- `intel_start_bus()` starts a freshly powered link.
- `intel_start_bus_after_reset()` restarts after runtime resume paths that used a bus reset or teardown.
- `intel_start_bus_after_clock_stop()` restarts after clock stop without full reinitialization.
- `intel_stop_bus()` stops enumeration work, optionally enters clock stop, disables Cadence interrupts, powers the link down, and sets wake state.
- `intel_pre_bank_switch()` and `intel_post_bank_switch()` implement Intel multi-link sync callbacks.
- `struct sdw_intel`, `struct sdw_cdns`, and `struct sdw_bus` are the shared runtime objects.

## Control Flow
Fresh bus start soft-resets Cadence, arms multi-link sync if needed, initializes Cadence, requests a config update, triggers sync-go for multi-link operation, waits for config update to clear, enables interrupts, exits bus reset, checks self-clearing bits, and schedules delayed enumeration.

Resume after reset distinguishes clock-stop0 from full power loss. If context was not preserved, it clears slave status, optionally arms sync, and reinitializes Cadence before restarting the clock and repeating config-update, interrupt, and reset-exit sequencing. Resume after clock stop only restarts the clock, enables interrupts, checks bits, and schedules enumeration.

Stop cancels delayed enumeration, optionally requests Cadence clock stop, disables interrupts, powers down through generation-specific ops, and enables or disables wake based on whether clock stop succeeded. Bank-switch pre/post routines arm command sync and issue one shared sync-go when any link still has `CMDSYNC` set.

## Dependencies
This file depends on Cadence master helpers, Intel operation wrappers from `intel.h`, SoundWire bus helpers, and ACPI/SoundWire register definitions. It relies on generation-specific link power and sync implementations supplied by `intel.c` or `intel_ace2x.c`.

## Integration Points
- Called through `sdw_intel_*` inline wrappers in `intel.h`.
- Used by `intel_auxdevice.c` during startup, runtime PM, and system PM.
- Participates in common `stream.c` bank switching through bus master ops.
- Schedules Cadence delayed attach work that drives enumeration after bus start.

## Risks
- Ordering is hardware-sensitive; config update, sync arm/go, interrupt enable, and reset exit must stay in the documented sequence.
- Errors after partial resume may leave interrupts enabled or delayed work scheduled depending on where failure occurs.
- `intel_stop_bus()` powers down after interrupt disable; failures in power-down leave the caller with a stopped bus and an error to recover from.
- Multi-link post-bank-switch assumes one callback triggers `SYNCGO` and others no-op based on shared `CMDSYNC`.

## Test and Build Signals
Runtime signals include no Cadence soft reset/config update/reset-exit timeouts, delayed attach work firing after startup/resume, successful clock-stop and wake enablement on runtime suspend, and working multi-link bank switches. Tests should cover no-slave links, clock_stop0 resume, bus reset resume, teardown resume, and error injection in Cadence helper returns.
