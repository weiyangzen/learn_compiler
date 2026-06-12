# Research: sources/linux/drivers/mmc/host/sdhci-pltfm.c

## Purpose
Generic helper implementation for SDHCI platform devices. It provides common host allocation, MMIO/IRQ discovery, property-derived quirks, default SDHCI operations, add/remove helpers, and simple system sleep PM for platform glue drivers.

## Important APIs/Data Structures
- `sdhci_pltfm_clk_get_max_clock()` returns the rate of `struct sdhci_pltfm_host::clk`.
- `sdhci_get_property()` translates firmware properties such as `sdhci,auto-cmd12`, `bus-width`, `wp-inverted`, `broken-cd`, `no-1-8-v`, and `clock-frequency` into SDHCI quirks or platform-host fields.
- `sdhci_pltfm_init()` maps resource 0, obtains IRQ 0, allocates an `sdhci_host`, applies `sdhci_pltfm_data`, and stores driver data.
- `sdhci_pltfm_init_and_add_host()` combines init, property parsing, and `sdhci_add_host()`.
- `sdhci_pltfm_remove()`, `sdhci_pltfm_suspend()`, and `sdhci_pltfm_resume()` implement common teardown and sleep PM.

## Control Flow
Platform drivers call `sdhci_pltfm_init()` or `sdhci_pltfm_init_and_add_host()` from probe. Initialization maps registers, fetches the IRQ, allocates host-private storage sized for `struct sdhci_pltfm_host` plus caller-private data, and installs either caller-provided ops or default ops. Property parsing adds quirks before registration. Remove calls `sdhci_remove_host()` and marks the controller dead if the interrupt-status register reads all ones. Sleep suspend marks retune as needed, suspends the SDHCI host, then disables the platform clock; resume enables the clock first and resumes the host.

## Dependencies
- Includes Linux error, module, property, and optional PowerPC machine APIs.
- Depends on `sdhci-pltfm.h`, SDHCI core helpers, device properties, platform resources, clocks, and MMC retune APIs.
- Has PowerPC compatibility handling for legacy write-protect inversion on specific machines.

## Integration Points
- Used by many platform drivers in this group: PIC32, PXA variants, Spreadtrum, and ST.
- Exports its helpers and `sdhci_pltfm_pmops` for modules.
- `sdhci_get_of_property()` in the header aliases to `sdhci_get_property()` for older caller naming.

## Risks
- Property-derived quirks are broad and affect command sequencing, card detection, write protect, and voltage switching.
- `sdhci_pltfm_remove()` does not disable clocks itself; caller drivers must pair it with their own resource cleanup.
- PM helpers assume `pltfm_host->clk` is valid when used by a caller.
- Compatibility quirks for Freescale and PowerPC machines can surprise generic users if compatible strings are reused incorrectly.

## Test/Build Signals
- Build signals include exported symbol resolution for platform glue drivers.
- Runtime validation is mostly indirect: platform drivers should map resources, register an MMC host, honor firmware quirks, and suspend/resume cleanly.
- Property tests should verify `bus-width`, `broken-cd`, `wp-inverted`, `no-1-8-v`, and `clock-frequency` effects on host fields.
