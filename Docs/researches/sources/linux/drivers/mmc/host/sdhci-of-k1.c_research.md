# Research: sources/linux/drivers/mmc/host/sdhci-of-k1.c

## Purpose

This file implements the SpacemiT K1/K3 SDHCI platform driver. It adapts SpacemiT-specific MMC, TX clock, PHY, DLL, pad, clock, and reset controls to the generic SDHCI core. The driver particularly handles HS200/HS400/eMMC behavior, enhanced strobe, and SoC-specific quirks for K1 versus K3.

## Important APIs/Data Structures

- `struct spacemit_sdhci_host` stores the enabled `core` and `io` clocks, with the IO clock used as the SDHCI platform clock.
- Register macros define SpacemiT-specific MMC control, TX config, PHY control/function, DLL config/status, and pad config registers.
- Bit helpers `spacemit_sdhci_setbits()`, `spacemit_sdhci_clrbits()`, and `spacemit_sdhci_clrsetbits()` centralize read-modify-write operations.
- `spacemit_sdhci_ops` overrides max clock, reset, bus width, clock setting, and UHS signaling.
- `spacemit_sdhci_k1_pdata` and `spacemit_sdhci_k3_pdata` provide compatible-specific quirk sets.

## Control Flow

`spacemit_sdhci_probe()` obtains match data, allocates a platform host, parses MMC and SDHCI OF properties, installs HS400/eMMC MMC host callbacks when MMC is supported, marks the host as requiring RSP busy, enables clocks, deasserts resets, and registers the host with `sdhci_add_host()`.

On full reset, `spacemit_sdhci_reset()` performs the generic reset and then enables PHY function/PLL bits, programs pad drive and RX bias, and marks card mode for MMC-capable hosts. `spacemit_sdhci_set_uhs_signaling()` sets HS200/HS400 mode bits before invoking generic SDHCI signaling and forces 1.8 V host control for SDIO-capable hosts. `spacemit_sdhci_set_clock()` selects the TX internal clock source for SDR50 and below, then delegates to generic clock setup.

HS400 transitions use MMC callbacks: pre-select sets HS400 mode, complete initializes the PHY DLL, downgrade clears HS400/HS200/enhanced-strobe and RFIFO bits while cycling the PHY function, and enhanced strobe toggles the strobe bit plus DLL init.

## Dependencies

The file depends on MMC/SDHCI platform APIs, OF match data, common clock framework, reset framework, delay and polling helpers, and SDHCI/MMC timing constants. It includes both `sdhci.h` and `sdhci-pltfm.h`.

## Integration Points

The OF match table binds `"spacemit,k1-sdhci"` and `"spacemit,k3-sdhci"` to different platform-data quirk sets. The driver integrates with the MMC core through HS400 callbacks and with `sdhci_ops` for reset, signaling, and clock changes. It expects device-tree clocks named `"core"` and `"io"` and optional resets named `"axi"` and `"sdh"`.

## Risks

The driver uses direct register writes for PHY/DLL sequencing; incorrect order can break high-speed modes while legacy modes still work. `spacemit_sdhci_get_clocks()` returns `-EINVAL` rather than preserving underlying clock errors, which can hide probe-defer reasons. The K1 quirk set marks broken 64-bit DMA while K3 does not, so platform data must match the actual hardware. Forcing 1.8 V in `HOST_CONTROL2` for SDIO-capable hosts is another integration-sensitive choice.

## Test/Build Signals

Build coverage requires MMC, SDHCI platform, OF, clocks, resets, and polling helpers. Runtime validation should cover K1 and K3 compatibles, probe with both clocks present, reset sequencing, eMMC HS200/HS400 transitions, enhanced strobe enable/disable, SDIO voltage behavior, and suspend/resume via generic platform handling. HS400 tests should watch for the DLL lock warning emitted when `SPACEMIT_SDHC_PHY_DLLSTS` does not assert within 100 microseconds.
