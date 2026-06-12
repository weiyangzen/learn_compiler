# Research: sources/linux/drivers/mmc/host/sdhci-of-bst.c

## Purpose

This file implements the Black Sesame Technologies C1200 SDHCI driver. It customizes clock/reset management through separate CRM registers, tunes a delay chain, handles eMMC reset behavior, adjusts MBIU burst mode on power changes, and allocates a reserved SRAM bounce buffer for a 32-bit-limited DMA engine.

## Important APIs and Data Structures

- `struct sdhci_bst_priv` stores the CRM register mapping.
- `union sdhci_bst_rx_ctrl` describes fields in `SDEMMC_CRM_RX_CLK_CTRL`.
- `sdhci_bst_ops` overrides clock, bus width, UHS signaling, min/max clock, reset, power, timeout, platform tuning, and voltage switch callbacks.
- `sdhci_bst_pdata` sets quirks for broken ADMA, delayed power, broken clock base, inverted write protect, broken DDR50, tuning workaround, and broken ACMD23.
- Bounce-buffer helpers allocate/free a fixed 32 KiB coherent buffer from reserved memory.

## Control Flow

Probe initializes an SDHCI platform host, parses MMC and SDHCI OF properties, maps CRM registers from the second resource, initializes a reserved-memory device, allocates a 32 KiB coherent bounce buffer, and calls `sdhci_add_host()`. Remove frees the bounce buffer and delegates host removal to `sdhci_pltfm_remove()`.

Clock setup calculates a divider against a fixed 200 MHz source, disables card and PLL clocks, programs timer divider and RX clock phase fields in CRM, disables BCLK, writes the BCLK divider, reenables BCLK, mirrors divider bits into SDHCI clock control, enables PLL, card clock, and internal clock. Setting clock to zero disables card, internal, and PLL bits.

Reset uses the vendor pointer plus eMMC control offset to assert/deassert eMMC reset around `sdhci_reset()` when the host is eMMC-only. Power-on enables MBIU burst mode; power-off disables burst mode, BCLK, RX update, and voltage-stable power. Tuning iterates 32 delay-chain settings, sends tuning, records valid windows before and after the first failure, selects the midpoint of the longer window, writes the final delay chain, and confirms internal clock stability.

## Dependencies

The file depends on bitfield helpers, DMA coherent allocation, OF reserved memory, iopoll, platform resources, and SDHCI platform/core helpers. It calls `mmc_of_parse()`, `sdhci_get_of_property()`, `of_reserved_mem_device_init_by_idx()`, `dma_alloc_coherent()`, `mmc_send_tuning()`, and `sdhci_add_host()`.

## Integration Points

The OF match table binds `bst,c1200-sdhci`. Device tree must provide normal SDHCI resources plus a second CRM register resource and a reserved-memory region at index 0 for the bounce buffer. The driver relies on MMC capability `MMC_CAP2_NO_SD` to select eMMC reset behavior.

## Risks

The visible source contains a duplicated `static void sdhci_bst_set_timeout(...)` declaration line immediately before the function body, which is a likely compile error. Clock divider calculation is integer-only and lacks explicit rounding-up behavior, so requested rates may be exceeded when 200 MHz is not divisible by the target. Tuning window tracking initializes invalid windows to `-1`; all-fail or unusual pass/fail patterns can select delay 0 without reporting tuning failure. The bounce buffer assumes reserved memory is present and suitable for the controller's DMA limitation.

## Test and Build Signals

There is no in-file unit test. The duplicated timeout signature is the strongest build signal to check first. Runtime signals include internal-clock stabilization errors, bounce-buffer allocation failures, and host-add failures. Functional testing should cover reserved-memory DMA, clock rates near min/max, eMMC reset, power-off cleanup, voltage switching, and tuning across high-speed modes.
