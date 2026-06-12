# Research: sources/linux/drivers/mmc/host/sdhci-of-dwcmshc.c

## Purpose

This file is the platform driver for Synopsys DesignWare Cores Mobile Storage Host Controller (DWC MSHC) SDHCI-compatible blocks. It binds both generic `"snps,dwcmshc-sdhci"` instances and many SoC-specific integrations, including Rockchip RK3568/RK3576/RK3588, T-Head TH1520, Sophgo CV18xx/SG2042, ESWIN EIC7700, Canaan K230, HPE GSC, and ACPI BlueField-3. The driver layers vendor register programming, PHY setup, tuning, clock/reset handling, CQHCI support, and DMA descriptor workarounds on top of the common `sdhci-pltfm` core.

## Important APIs/Data Structures

- `struct dwcmshc_priv` stores shared runtime state: core/bus/extra clocks, vendor-area offsets, platform data, SoC private pointer, delay-line value, and flags such as fixed 1.8 V IO.
- `struct dwcmshc_pltfm_data` wraps `struct sdhci_pltfm_data` and adds optional `cqhci_host_ops`, `init`, and `postinit` hooks.
- SoC-specific private/platform structs include `rk35xx_priv`, `rockchip_pltfm_data`, `eic7700_priv`, `k230_priv`, and `k230_pltfm_data`.
- Several `struct sdhci_ops` tables select per-SoC behavior for clocking, reset, UHS signaling, tuning, CQE IRQs, and ADMA descriptor emission.
- `dwcmshc_cqhci_init()` allocates and initializes a `struct cqhci_host`, mapping CQHCI MMIO at vendor-specific area 2.
- `dwcmshc_adma_write_desc()` and `dwcmshc_set_tran_desc()` split DMA/CQE descriptors at 128 MB boundaries.

## Control Flow

`dwcmshc_probe()` obtains match data, allocates the SDHCI platform host, expands the ADMA table count for 128 MB boundary splitting, enables OF clocks, parses MMC/device-tree properties, discovers vendor-specific area 1, installs MMC host-operation overrides, and invokes platform-specific `init`. It enables SDHCI v4 mode when supported, configures runtime PM, calls `sdhci_setup_host()`, optionally initializes CQHCI when `supports-cqe` is present, runs `postinit`, and finally registers the host with `__sdhci_add_host()`.

The common request path routes through `dwcmshc_request()`, which checks Auto CMD23 conflicts before calling `sdhci_request()`. The tuning path is layered: the default `dwcmshc_execute_tuning()` delegates to generic SDHCI tuning and then resets data on success, while TH1520, CV18xx, SG2042, and EIC7700 use platform-specific tuning routines. Clock and reset operations are similarly selected through the matched `sdhci_ops`.

Remove and power management reverse host registration and clock/runtime state. System suspend stops CQHCI if enabled, suspends SDHCI, and disables core/bus/extra clocks; resume re-enables clocks before resuming SDHCI/CQHCI. Runtime suspend/resume only disables or enables the card clock.

## Dependencies

The file depends on Linux MMC/SDHCI core APIs, `sdhci-pltfm`, CQHCI (`cqhci.h`, `sdhci-cqhci.h`), clock/reset frameworks, runtime PM, regmap/syscon, DMA mask APIs, firmware match data, ACPI, and ARM SMCCC for BlueField-3 reset. OF properties and compatibles drive most integration choices, while ACPI IDs cover `"MLNXBF30"`.

## Integration Points

The primary integration surface is the `sdhci_pltfm` host allocation and registration flow. The driver overrides selected `mmc_host_ops` (`request`, `execute_tuning`, `hs400_enhanced_strobe`) and SDHCI core operations via platform data. CQHCI is integrated through MMC `caps2` flags and `cqhci_init()`. SoC glue hooks touch syscon registers, reset lines, power domains, extra named clocks, and vendor PHY/DLL registers. OF match table entries map each compatible to its data table, so adding a new SoC usually means adding a data object, ops table if needed, and match entry.

## Risks

The largest behavioral risk is the amount of SoC-specific register programming hidden behind shared callbacks. Clock, reset, PHY, and tuning sequences are timing-sensitive and can regress only one compatible. The 128 MB descriptor split must keep ADMA/CQE descriptor semantics correct for zero length, boundary-aligned, and multi-segment transfers. CQHCI setup temporarily enables the internal clock and must cleanly disable capabilities on failure. PM paths assume clocks and CQHCI state match probe initialization; mismatches can leave a card clock running, lose retuning state, or access vendor registers while clocks are off.

## Test/Build Signals

Build coverage comes from enabling the DWC MSHC SDHCI platform driver with MMC, SDHCI platform, CQHCI, OF, optional ACPI, regmap, clock, and reset support. Useful runtime signals include successful probe messages for the relevant compatible, correct clock enable/disable behavior across suspend/resume, successful HS200/HS400 tuning, CQE enablement when `supports-cqe` is present, and absence of DMA errors on buffers crossing 128 MB boundaries. Hardware validation should cover at least one generic DWC instance and the SoC-specific timing paths touched by Rockchip, TH1520/CV18xx/SG2042/EIC7700/K230 data.
