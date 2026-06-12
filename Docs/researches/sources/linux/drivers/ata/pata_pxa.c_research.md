# Research: sources/linux/drivers/ata/pata_pxa.c
## Purpose
This file implements a DMA-capable PATA driver for PXA platforms that use the generic DMAengine framework instead of a classic PCI-style Bus Master IDE block. It maps the PXA register layout into libata's BMDMA callback model.

## Important APIs/Data Structures
`struct pata_pxa_data` stores the DMA channel, last submitted cookie, and a completion used by the transfer-finish path. The important callbacks are `pxa_qc_prep()`, `pxa_bmdma_setup()`, `pxa_bmdma_start()`, `pxa_bmdma_stop()`, `pxa_bmdma_status()`, `pxa_irq_clear()`, `pxa_check_atapi_dma()`, and `pxa_ata_probe()`.

## Control Flow
Probe validates four resources, maps command, control, and DMA windows, computes register offsets from platform data, requests a DMA channel named `data`, configures it for 16-bit slave transfers, and activates a one-port libata host. For each DMA command, libata first calls `pxa_qc_prep()` to build a DMAengine descriptor, then `pxa_bmdma_setup()` issues the ATA command, `pxa_bmdma_start()` launches the DMA transaction, and `pxa_bmdma_stop()` waits for completion before tearing the channel down.

## Dependencies
The file depends on libata BMDMA hooks, the DMAengine API, platform resources, completions, and the `platform_data/ata-pxa.h` contract for `reg_shift` and `irq_flags`. It also assumes the platform provides a DMA resource window and a usable named DMA channel.

## Integration Points
This is a platform driver named `pata_pxa`, not a PCI driver, so board or machine code must provide the resources and platform data. The libata-visible host exposes both PIO and MWDMA capability masks, but ATAPI DMA is explicitly disabled through `pxa_check_atapi_dma()`.

## Risks
The DMA completion wait path appears suspicious because it logs a timeout when `wait_for_completion_timeout()` returns nonzero, which is the opposite of the usual kernel convention. That kind of subtle completion-handling bug can make DMA debugging hard, and the driver's dependence on DMAengine configuration means mismatched bus-width or burst settings can fail far away from the ATA-facing code.

## Test/Build Signals
The platform alias and successful DMA-channel acquisition are the clearest integration signals. Runtime errors from `prep_slave_sg()` or DMA configuration failure also provide direct evidence that the nontrivial DMA path is being exercised rather than silently falling back to pure PIO.
