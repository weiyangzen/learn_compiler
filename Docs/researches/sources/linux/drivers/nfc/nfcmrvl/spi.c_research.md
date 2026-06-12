# Research: sources/linux/drivers/nfc/nfcmrvl/spi.c

## Purpose
Implements the SPI transport for Marvell NFC controllers. It connects the generic `nfcmrvl` NCI core to Linux `nci_spi`, handles the controller interrupt, manages the SPI slave handshake, and exposes device-tree/SPI driver registration.

## Important APIs/data structures
`struct nfcmrvl_spi_drv_data` stores the SPI device, `nci_spi` helper instance, handshake completion, Marvell private pointer, and transport flags. `spi_ops` provides open, close, send, and firmware-download config update callbacks. The IRQ thread is `nfcmrvl_spi_int_irq_thread_fn()`.

## Control flow
Probe allocates transport state, parses platform/DT IRQ, requests a falling-edge threaded IRQ, registers the common NCI device as `NFCMRVL_PHY_SPI`, enables firmware download support, allocates an `nci_spi` helper, and initializes the handshake completion. Send reinitializes the completion, sets `SPI_WAIT_HANDSHAKE`, appends a dummy byte required by the controller DMA behavior, and calls `nci_spi_send()`. The IRQ thread either completes the handshake wait or reads an SPI packet and passes it to `nfcmrvl_nci_recv_frame()`.

## Dependencies
Uses Linux SPI, interrupt handling, OF IRQ parsing, NFC NCI SPI helpers, completions, and common Marvell APIs.

## Integration points
Device binding uses compatible `marvell,nfc-spi` or SPI ID `nfcmrvl_spi`. Firmware download can change transfer speed through `nfcmrvl_spi_nci_update_config()`, which writes `xfer_speed_hz` from the firmware header config.

## Risks
IRQ semantics are overloaded: the same falling edge can mean handshake completion or data-ready depending on `SPI_WAIT_HANDSHAKE`. Appending a dummy byte mutates the skb before `nci_spi_send()`, so callers must have tailroom from common registration. Probe does not visibly handle `nci_spi_allocate_spi()` failure before returning success.

## Test/build signals
Build requires SPI and NCI SPI support. Runtime signals include successful IRQ registration, valid `nci_spi_read()` frames, no `failed to read spi packet` logs, and correct firmware download speed changes.
