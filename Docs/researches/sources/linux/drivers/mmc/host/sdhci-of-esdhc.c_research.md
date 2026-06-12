# Research: sources/linux/drivers/mmc/host/sdhci-of-esdhc.c

## Purpose

This file implements the Open Firmware platform SDHCI driver for Freescale/NXP eSDHC controllers. eSDHC is SDHCI-like but has 32-bit register access rules, register layout differences, endianness variants, clock quirks, tuning errata, and SoC-specific voltage switching behavior. The driver adapts those controllers to the common SDHCI/MMC core while preserving compatibility for older PowerPC and QorIQ platforms.

## Important APIs/Data Structures

- `struct esdhc_clk_fixup` provides timing-indexed maximum clock overrides for SoCs with known SD default or mode-specific limits.
- `struct sdhci_esdhc` stores vendor/spec versions, erratum flags, software tuning state, peripheral clock rate, clock fixup data, and the current division ratio.
- `sdhci_esdhc_be_ops` and `sdhci_esdhc_le_ops` provide endian-specific read/write callbacks plus eSDHC clock, DMA, reset, bus-width, tuning, signaling, and IRQ hooks.
- `esdhc_readl_fixup()`, `esdhc_readw_fixup()`, `esdhc_readb_fixup()`, and write fixup helpers translate eSDHC register behavior into SDHCI register semantics.
- `soc_device_attribute` tables identify affected QorIQ revisions for host-version, clock-division, pulse-detection, and tuning errata.

## Control Flow

`sdhci_esdhc_probe()` chooses big-endian or little-endian platform data from the `little-endian` property, initializes the platform host, overrides MMC operations for voltage switching, tuning, and HS400 DDR preparation, then calls `esdhc_init()`. Initialization reads the host version, applies SoC erratum flags, chooses any clock fixup from OF match data, derives peripheral clock rate, and programs `ESDHC_DMA_SYSCTL` to select the correct clock source.

After generic OF property parsing, probe applies additional quirk bits based on vendor version, compatible strings, and SoC match tables. It calls `mmc_of_parse()`, parses voltage support, and registers the host with `sdhci_add_host()`.

The clock path in `esdhc_of_set_clock()` computes pre-divider/divider values, applies clock fixups, handles limited clock division for HS400, waits for clock stabilization, and performs extra HS400 DLL/tuning block setup. The tuning path enables the tuning block, raises timeout control, tries hardware tuning, checks erratum-specific window conditions, and may fall back to software tuning windows or reduced clock retries. Reset preserves bus width and interrupt enables for older vendor versions and clears tuning/DLL bits for newer spec revisions.

## Dependencies

The driver depends on `sdhci-pltfm`, eSDHC register definitions from `sdhci-esdhc.h`, OF matching and address mapping, clock APIs, DMA mask setup, `soc_device_match()`, MMC timing/capability helpers, and iopoll/ktime delay helpers. Voltage switching optionally maps a system configuration node compatible with Freescale/NXP SCFG blocks.

## Integration Points

The file integrates with SDHCI through custom register accessors and `sdhci_ops`, with the MMC core through host ops for voltage switch, tuning, and HS400 preparation, and with platform firmware through OF compatible strings such as `fsl,ls1021a-esdhc`, `fsl,ls1046a-esdhc`, and older PowerPC eSDHC variants. It also interacts with DMA setup via `esdhc_of_enable_dma()` and the ADMA workaround callback.

## Risks

The register accessor fixups are central risk points because all SDHCI core register traffic flows through them and eSDHC packs smaller SDHCI registers into 32-bit registers differently. Clock calculation and tuning erratum handling are fragile; incorrect division ratios can break HS200/HS400 or make tuning falsely pass. Voltage switching maps a global SCFG node and writes big-endian configuration registers, so platform binding mistakes can affect unrelated hardware. Several quirks are keyed by SoC family/revision and compatible strings, which means a missing match entry can silently select unsafe default behavior.

## Test/Build Signals

Build signals require MMC, SDHCI platform, OF, Freescale eSDHC definitions, clock, DMA, and SoC device support. Runtime validation should include big-endian and little-endian register access, legacy SD, high-speed SD/eMMC, HS200/HS400 tuning on affected QorIQ devices, suspend/resume register restoration, DMA operation including ADMA workaround cases, and 1.8 V voltage switching on SCFG-backed systems. Useful failures include clock-stable timeouts, DLL lock timeouts, tuning `-EAGAIN` loops, and incorrect card detection or busy handling on older SoCs.
