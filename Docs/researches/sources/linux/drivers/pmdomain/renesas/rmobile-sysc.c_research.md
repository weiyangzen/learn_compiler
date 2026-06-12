# Research: sources/linux/drivers/pmdomain/renesas/rmobile-sysc.c

## Purpose
This driver implements generic PM-domain support for older Renesas R-Mobile SYSC bindings. It discovers PM domains from device-tree child nodes and drives simple power-down/wakeup registers.

## Important APIs/Data Structures
`struct rmobile_pm_domain` embeds `generic_pm_domain` and stores the SYSC base, bit shift, optional governor, and optional suspend hook. `special_pds` records domains containing CPUs, consoles, debug ETM blocks, or memory controllers so the driver can mark them always-on or use special suspend behavior.

## Control Flow
`postcore_initcall(rmobile_init_pm_domains)` scans `renesas,sysc-rmobile` nodes, maps registers, finds the `pm-domains` child, scans special devices once, and recursively creates domains from child nodes. `rmobile_setup_pm_domain()` chooses flags and governors based on special domain type. Power-down optionally calls a suspend hook, writes `SPDCR`, and waits for the request bit to clear. Power-up writes `SWUCR` and waits for the wakeup bit.

## Dependencies
The driver depends on OF tree traversal, OF address mapping, generic PM domains, Renesas CPG MSTP attach helpers, PM clocks, console suspend state, and register polling helpers.

## Integration Points
Each child power-domain node becomes a simple genpd provider and can contain nested child domains. Devices point to these nodes with `power-domains`. Clock handling is integrated through `cpg_mstp_attach_dev()` and `GENPD_FLAG_PM_CLK`.

## Risks
The recursive DT-driven model trusts the `reg` bit index and hierarchy. A domain containing the active console, CPU, debug, or memory controller must be detected correctly or power-down can break suspend/debug/runtime operation. The polling call in power-down does not propagate timeout failures, so hardware issues may only appear as later device faults.

## Test/Build Signals
Build with `CONFIG_SYSC_RMOBILE`. Runtime signals include mapped SYSC nodes, provider registration for each domain child, correct special-domain debug logs, and successful runtime PM of devices without losing console or memory-controller access.
