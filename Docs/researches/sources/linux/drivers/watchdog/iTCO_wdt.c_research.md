# Research: sources/linux/drivers/watchdog/iTCO_wdt.c

## Purpose
This file implements the Intel TCO watchdog driver for ICH/PCH-family chipsets. It supports multiple TCO hardware versions, chipset NO_REBOOT control, SMI watchdog-clear disabling, suspend-to-idle handling, and watchdog-core registration from platform data.

## Important APIs/data structures
`struct iTCO_wdt_private` embeds the watchdog device and stores TCO version, TCO/SMI resources, optional GCS/PMC mapping, PCI parent, suspend state, and NO_REBOOT update callback/private data. Helper callbacks update NO_REBOOT via PCI config, memory-mapped registers, TCO control register, PMC GCR, or no-op fallback. Tick conversion helpers handle version-specific time units.

## Control flow
Probe validates platform data, obtains I/O resources, sets up the NO_REBOOT update method, maps GCS/PMC when needed, clears NO_REBOOT, optionally disables SMI watchdog clearing, reserves TCO I/O space, clears status bits by version, initializes watchdog core data, detects already-running hardware, sets timeout, and registers the watchdog. Start clears NO_REBOOT, reloads, and clears TCO halt. Stop sets halt and restores NO_REBOOT. Ping reloads, with v1 extra status clearing. Set_timeout validates and writes version-specific timer fields. PM noirq suspend stops active watchdogs only when needed; resume restarts if suspended.

## Dependencies
The driver depends on platform data `itco_wdt_platform_data`, Intel PMC support for some devices, PCI parent access, ACPI sleep-state helpers, I/O-port resources, MMIO resources, and watchdog core.

## Integration points
It binds as platform driver `iTCO_wdt` with alias `platform:iTCO_wdt`, usually created by Intel LPC/PMC plumbing. Module parameters `heartbeat`, `nowayout`, and `turn_SMI_watchdog_clear_off` control policy.

## Risks
NO_REBOOT handling is chipset-version sensitive; failure disables the device because hardware/BIOS may prevent reboot. Timer units differ between v3 and older versions. SMI resource absence is fatal only for selected versions based on the module parameter.

## Test/build signals
Build should cover ACPI and non-ACPI variants, PMC and non-PMC NO_REBOOT paths, and all supported TCO versions. Runtime validation should test timeout bounds per version, already-running detection, NO_REBOOT failure, suspend-to-idle stop/restart, and status clearing.
