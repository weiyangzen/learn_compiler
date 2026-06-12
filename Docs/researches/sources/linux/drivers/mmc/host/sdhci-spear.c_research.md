# Research: sources/linux/drivers/mmc/host/sdhci-spear.c

## Purpose
Minimal SDHCI platform driver for ST SPEAr SoCs. It allocates a generic SDHCI host, maps resources, enables a fixed-rate clock, optionally uses GPIO card detect, applies a broken-ADMA quirk, and provides simple sleep PM.

## Important APIs/Data Structures
- `struct spear_sdhci` stores the controller clock.
- Local `sdhci_pltfm_ops` uses generic SDHCI clock, bus-width, reset, and UHS signaling callbacks.
- `sdhci_probe()` performs allocation, MMIO mapping, IRQ lookup, clock enable/rate setup, optional card-detect GPIO acquisition, and host registration.
- `sdhci_remove()` removes the host and disables the clock.
- `sdhci_suspend()` and `sdhci_resume()` wrap SDHCI sleep PM with clock disable/enable.

## Control Flow
Probe allocates an SDHCI host against the parent device if one exists, maps resource 0, assigns IRQ 0, sets `SDHCI_QUIRK_BROKEN_ADMA`, gets and enables the controller clock, requests a 50 MHz clock rate, optionally requests a `cd` GPIO descriptor, and calls `sdhci_add_host()`. Remove checks whether the controller register space appears dead, removes the host, and disables the clock. Suspend marks retune if needed, suspends the host, and disables the clock; resume enables the clock then resumes the host.

## Dependencies
- Uses generic SDHCI core APIs directly rather than `sdhci-pltfm.c`.
- Depends on Linux clock, platform resource, OF, MMC slot GPIO, and PM APIs.
- Matches device tree compatible `st,spear300-sdhci`.

## Integration Points
- Registered as platform driver named `sdhci`.
- Optional card-detect GPIO integrates through `mmc_gpiod_request_cd()`.
- SDHCI core sees only generic ops plus the broken ADMA quirk.

## Risks
- The driver name `sdhci` is generic and could be confusing in platform-driver diagnostics.
- Clock rate is requested as 50 MHz without failing probe if `clk_set_rate()` fails.
- It does not use common `sdhci_pltfm` helpers, so behavior can diverge from other platform SDHCI drivers.
- Card-detect GPIO defer is handled, but other GPIO errors are ignored.

## Test/Build Signals
- Build signals include slot-gpio, OF, and SDHCI core availability.
- Runtime checks should confirm MMIO/IRQ mapping, 50 MHz or actual clock rate, broken-ADMA fallback behavior, GPIO card detect if present, and card access after suspend/resume.
- Removal should be tested both with live hardware and with dead-register detection.
