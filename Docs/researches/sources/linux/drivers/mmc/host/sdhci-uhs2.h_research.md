# Research: sources/linux/drivers/mmc/host/sdhci-uhs2.h

## Purpose
`sdhci-uhs2.h` defines the SDHCI UHS-II register map, bit fields, interrupt masks, capability/settings offsets, and exported helper prototypes used by SDHCI UHS-II host support. It is the local contract between UHS-II-aware host drivers and `sdhci-uhs2.c`.

## Important APIs/data structures
The header defines Category C/B UHS-II register offsets such as `SDHCI_UHS2_BLOCK_SIZE`, `SDHCI_UHS2_BLOCK_COUNT`, `SDHCI_UHS2_CMD_PACKET`, `SDHCI_UHS2_TRANS_MODE`, `SDHCI_UHS2_CMD`, `SDHCI_UHS2_RESPONSE`, `SDHCI_UHS2_SW_RESET`, `SDHCI_UHS2_TIMER_CTRL`, and the UHS-II interrupt status/enable registers. Key bit groups include transfer-mode bits, command packet-length and control bits, reset bits, timer deadlock mask, error interrupt masks, settings masks, and capability masks for lanes, address width, device type, topology, PHY range, link revision, FCU count, host type, block length, and data gap.

It forward-declares `struct sdhci_host`, `struct mmc_command`, and `struct mmc_request`, and exports prototypes for `sdhci_uhs2_dump_regs()`, `sdhci_uhs2_reset()`, `sdhci_uhs2_set_power()`, `sdhci_uhs2_set_timeout()`, `sdhci_uhs2_add_host()`, `sdhci_uhs2_remove_host()`, `sdhci_uhs2_clear_set_irqs()`, and `sdhci_uhs2_irq()`.

## Control flow
This file has no executable control flow. Its constants shape runtime control flow in `sdhci-uhs2.c`: reset helpers write `SDHCI_UHS2_SW_RESET`, timeout setup writes `SDHCI_UHS2_TIMER_CTRL`, request submission writes command packets and transfer mode, capability discovery reads the capability pointer block, configuration writes the settings pointer block, and IRQ handling classifies status bits through `SDHCI_UHS2_INT_ERROR_MASK`, `SDHCI_UHS2_INT_CMD_ERR_MASK`, and `SDHCI_UHS2_INT_DATA_ERR_MASK`.

## Dependencies
The header only includes `<linux/bits.h>` for `BIT()` and `GENMASK()`. Its function prototypes require SDHCI and MMC types supplied by including C files. It is intentionally lightweight so platform host drivers can include it without importing broad MMC internals from the header itself.

## Integration points
`sdhci-uhs2.c` is the primary consumer of these definitions, while external SDHCI host drivers can call the exported helpers declared here. The register definitions match SDHCI UHS-II capability and settings pointer layouts, making the header part of the ABI-like hardware description inside the driver tree.

## Risks
Incorrect masks or offsets would corrupt command packets, transfer-mode programming, capability decoding, or interrupt classification. Some symbolic values are tightly coupled to hardware layout, including packet length in bits 12:8 and the separation between command and data error masks. The header defines `SDHCI_UHS2_MAKE_BLKSZ()` but the implementation in the listed C file writes block size/count directly, so use of that macro should be checked carefully if future code starts relying on it.

## Test/build signals
Compile checks should cover all users of this header with UHS-II enabled. Runtime signals are indirect: successful capability parsing, settings programming, command submission, response reads, resets, and interrupt handling in `sdhci-uhs2.c` validate that offsets and masks align with the hardware behavior expected by the driver.
