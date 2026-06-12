# Research: sources/linux/drivers/mmc/host/sdhci-esdhc-mcf.c

## Purpose
`sdhci-esdhc-mcf.c` is the Freescale ColdFire eSDHC platform driver. It adapts a big-endian, non-standard eSDHC register layout to the SDHCI core, implements ColdFire clock calculation, handles DMA endianness swapping, and uses platform data for card-detect and bus-width configuration.

## Important APIs and Data Structures
- `struct pltfm_mcf_data` stores the `ipg`, `ahb`, and `per` clocks, deferred transfer-mode value (`aside`), and current bus-width bits.
- Big-endian accessors (`esdhc_mcf_readb_be`, `readw_be`, `readl_be`, `writeb_be`, `writew_be`, `writel_be`) translate SDHCI byte/word/long accesses, host-control layout, command/mode coalescing, and vendor DMA-error bit mapping.
- `esdhc_mcf_pltfm_set_clock` computes SD clock divisors from ColdFire PLL divider registers and programs eSDHC clock control.
- DMA endianness helpers swap 32-bit words after DMA reads and before writes to the bounce buffer.
- `sdhci_esdhc_ops` supplies reset, clock, timeout, bus width, BE accessors, bounce-buffer copy, and request completion hooks.

## Control Flow
Probe initializes an SDHCI platform host with ColdFire eSDHC data, sets `sdma_boundary` to zero, enables Auto CMD12, gets three named clocks, uses `per` as the SDHCI platform clock, enables clocks in order, initializes platform data for CD and bus width, sets up the SDHCI host, requires an allocated bounce buffer, and calls `__sdhci_add_host`.

During register access, transfer mode is saved until the command write so the driver can issue a combined transfer-mode/command register write. STOP commands are marked with `SDHCI_CMD_ABORTCMD`. Host-control reads/writes recompose shifted DMA and bus-width fields. Interrupt status maps vendor DMA error bit 28 to SDHCI ADMA error.

On request completion, DMA_FROM_DEVICE data is byte-swapped in the scatterlist before `mmc_request_done`. On writes through the bounce buffer, data is copied then swapped before the hardware sees it.

## Dependencies
The driver depends on `sdhci-pltfm.h`, shared `sdhci-esdhc.h`, ColdFire platform data from `<linux/platform_data/mmc-esdhc-mcf.h>`, named clocks, Linux delay helpers, MMC core, scatter-gather mapping iterators, and ColdFire PLL register definitions such as `MCF_PLL_DR`.

## Integration Points
- Platform driver name is `"sdhci-esdhc-mcf"` and configuration is platform-data based, not devicetree based in this file.
- `struct mcf_esdhc_platform_data` supplies card-detect type and max bus width.
- SDHCI integration uses `sdhci_pltfm_init`, `sdhci_setup_host`, `__sdhci_add_host`, and `sdhci_remove_host`.
- Clock integration requires named `ipg`, `ahb`, and `per` clocks and stores `per` in `pltfm_host->clk`.

## Risks
- The clock divisor code assumes `ri` and `rq` are assigned by finding a better delta; unusual requested clocks could expose uninitialized divisor variables if no candidate improves from the initial delta.
- Big-endian byte/word offset translation is subtle and easy to break, especially host-control recomposition and host-version offset correction.
- DMA endianness swapping is required for correctness; missing bounce buffer allocation is fatal.
- The controller lacks CMD23 support, so `SDHCI_QUIRK2_HOST_NO_CMD23` is mandatory for large/reliable-write workloads.
- Platform data is required; probe fails without it.

## Test and Build Signals
- Build coverage requires ColdFire eSDHC, SDHCI platform, platform data headers, clock framework, and MMC core.
- Runtime signals include successful enabling of all three clocks, platform-data CD/bus-width setup, bounce buffer allocation, big-endian register access, DMA read/write byte order correctness, timeout programming, and clean remove clock disable.
- Tests should include 1-bit and 4-bit cards, removable/permanent CD types, DMA reads and writes with nontrivial data patterns, STOP/CMD12 behavior, and large cards that would otherwise trigger CMD23.
