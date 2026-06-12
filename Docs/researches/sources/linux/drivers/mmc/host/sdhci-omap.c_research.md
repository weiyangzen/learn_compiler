# Research: sources/linux/drivers/mmc/host/sdhci-omap.c

## Purpose

This file implements the TI OMAP/AM/DRA/K2G SDHCI platform driver. OMAP controllers expose a standard SDHCI register window plus an OMAP-specific control block, requiring custom clock, voltage, pinctrl/iodelay, tuning, reset, SDIO wake, runtime PM, and capability handling. The driver bridges those platform details into the common SDHCI/MMC stack.

## Important APIs/Data Structures

- `struct sdhci_omap_data` contains per-compatible register offsets and flags such as `SDHCI_OMAP_REQUIRE_IODELAY` and `SDHCI_OMAP_SPECIAL_RESET`.
- `struct sdhci_omap_host` stores the mapped base, OMAP register offset, regulator/pinctrl/wake state, current timing/power/bus mode, tuning flag, and saved context registers.
- `sdhci_omap_readl()` and `sdhci_omap_writel()` access the OMAP-specific register block.
- `sdhci_omap_ops` overrides SDHCI clock, power, DMA, min/max clock, bus width, 74-clock init, reset, UHS signaling, IRQ, and timeout operations.
- MMC host-operation overrides handle signal voltage switching, `set_ios`, card busy polling, tuning, and SDIO IRQ enablement.

## Control Flow

`sdhci_omap_probe()` reads compatible match data, gets the memory resource, initializes the platform host, adjusts `host->ioaddr` and `mapbase` to the SDHCI subwindow, parses OF properties, applies DRA7 ES1.1-specific maximum clocks, obtains the functional clock and optional PBIAS regulator, then enables runtime PM before touching capability registers.

Probe computes voltage capabilities from `pbias` and `vqmmc`, installs OMAP-specific MMC host ops, optionally switches to external DMA if `dmas` exists and ADMA is unavailable, applies legacy non-removable handling, sets RSP-busy and power-off-card capabilities, runs `sdhci_setup_host()`, configures iodelay pinctrl states for DRA7-like platforms, and registers with `__sdhci_add_host()`. It also configures a named `"wakeup"` IRQ for SDIO wake if present.

Runtime operations are split across SDHCI ops and MMC ops. Clock changes program OMAP divisors and gate/un-gate the OMAP clock. Voltage switching coordinates CAPA/HCTL/AC12 bits, PBIAS, and `vqmmc`. Tuning scans DLL phase delay, chooses the best passing window, and handles temperature/capability-specific choices. Runtime suspend saves OMAP context, marks retune as needed for most tuning modes, selects idle pinctrl, and runtime resume restores context and the SDHCI host.

## Dependencies

The file depends on MMC/SDHCI platform APIs, OF matching and named IRQs, runtime PM and wake IRQ helpers, regulators, pinctrl, clocks, thermal zones, SoC revision matching, delay/ktime helpers, and optional external DMA support. It relies on `sdhci-pltfm` for host allocation but directly manipulates the register window offsets.

## Integration Points

OF compatibles include `ti,omap2430-sdhci`, `ti,omap3-sdhci`, `ti,omap4-sdhci`, `ti,omap5-sdhci`, `ti,dra7-sdhci`, `ti,k2g-sdhci`, `ti,am335-sdhci`, and `ti,am437-sdhci`. Board data may provide `fck`, `pbias`, `vqmmc`, `dmas`, iodelay pinctrl states by timing name, and a `"wakeup"` interrupt. The driver integrates with MMC capabilities by clearing unsupported modes when required pinctrl states are missing.

## Risks

The OMAP-specific and SDHCI register windows have different offsets; incorrect compatible data can make all register access wrong. PBIAS/vqmmc sequencing is delicate and failures can damage signaling reliability. The tuning algorithm depends on thermal-zone availability and DLL phase windows; platforms lacking `"cpu_thermal"` can fail tuning. Iodelay pinctrl state lookup mutates advertised capabilities, so missing pinctrl names silently reduce supported modes. Runtime PM context restore order is explicit, especially HCTL, and should not be casually rearranged.

## Test/Build Signals

Build coverage requires MMC SDHCI platform, OF, regulators, pinctrl, PM runtime, thermal, and TI SoC support. Runtime validation should cover each offset family, voltage switching at 1.8/3.0/3.3 V, PBIAS behavior, tuning across supported modes, DRA7 iodelay state selection, external DMA fallback, SDIO wake IRQ behavior, runtime suspend/resume context restoration, and special reset paths on OMAP4/5/AM335/AM437-style devices.
