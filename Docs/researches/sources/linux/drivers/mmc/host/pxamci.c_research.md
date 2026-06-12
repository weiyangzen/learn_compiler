# Research: sources/linux/drivers/mmc/host/pxamci.c

## Purpose
`pxamci.c` implements the PXA2xx/PXA3xx Multimedia Card Interface host driver named `pxa2xx-mci`. It handles a historically quirky controller with explicit clock stop/start sequencing, one-entry scatterlist DMA, SDIO IRQs on newer PXA parts, optional board-file and DT configuration, power/write-protect/card-detect GPIOs, and PXA errata workarounds.

## Important APIs and Data Structures
`struct pxamci_host` tracks the MMC host, lock, resource/MMIO base, clock rate/divisor, command attribute bits, interrupt mask, power mode, detect delay, GPIO/platform data, current request/command/data, RX/TX DMA channels, DMA cookie, DMA length, and direction. `pxamci_ops` provides `.request`, `.get_cd`, `.get_ro`, `.set_ios`, and `.enable_sdio_irq`. Hardware register names and bit definitions are imported from `pxamci.h`.

## Control Flow
`pxamci_probe()` allocates the host, sets MMC limits, parses optional OF data, gets the controller clock and OCR supply, configures capabilities based on CPU generation, maps registers, stops the clock, programs defaults, requests IRQ and RX/TX DMA channels, initializes optional platform GPIO/callback support, and registers the host. `pxamci_request()` stops the clock, prepares data DMA when present, sets command attributes, starts the command, and enables command completion IRQs. `pxamci_irq()` dispatches command completion, data completion, and SDIO IRQ events. Command completion reads the response FIFO, handles timeout/CRC errors and errata, then either enables data completion IRQ or finishes the request. Data completion unmaps DMA, sets `bytes_xfered`, and either sends a stop command or completes the request.

## Dependencies
The driver depends on PXA CPU detection helpers, platform data from `mmc-pxamci.h`, DMAengine, clock framework, regulators, GPIO descriptors, MMC slot GPIO helpers, and optional OF compatible `marvell,pxa-mmc`. It relies on separate DMA channels named `rx` and `tx`, and on register offsets/bit masks from the local header.

## Integration Points
MMC core integration is through `pxamci_ops`. Board-file integration includes `setpower`, `get_ro`, `init`, and `exit` callbacks plus detect delay and polarity fields. Device tree integration is limited to `mmc_of_parse()` and `pxa-mmc,detect-delay-ms`. Power may be controlled by regulator, GPIO, or platform callback. DMA callbacks are used mainly for write completion handling and buffer-part-full signaling.

## Risks
The controller has documented limitations: no reliable partial transfer count, clock must be stopped before touching some state, and 1- or 3-byte transfers are unsupported. DMA is restricted to one SG entry and page-sized segments. PXA27x errata alter response CRC handling and delay write DMA start until after command response. `pxamci_setup_data()` logs DMA setup failures but request flow still proceeds, so error propagation depends on later status. Interrupts are masked rather than cleared, matching hardware quirks but making mask state critical.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_PXA`, DMAengine, PXA CPU helpers, regulators, GPIO, and optional OF. Probe should fail cleanly if clocks, resources, IRQ, or DMA channels are absent. Runtime validation should cover clock divisor changes including 26 MHz-capable CPUs, regulator/GPIO/platform power paths, response parsing for short and 136-bit responses, read/write DMA, stop command issuance, SDIO IRQ enablement, card-detect callbacks, and remove-time DMA termination.
