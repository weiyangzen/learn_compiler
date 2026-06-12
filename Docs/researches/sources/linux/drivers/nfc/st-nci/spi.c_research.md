# Research: sources/linux/drivers/nfc/st-nci/spi.c

## Purpose

This file implements the SPI physical transport for ST-NCI controllers. It handles reset GPIO sequencing, SPI frame reads/writes, IRQ-driven receive, secure-element presence properties, and NDLC/core registration.

## Important APIs/Data Structures

- `struct st_nci_spi_phy` stores the SPI device, NDLC context, IRQ state, reset GPIO, and secure-element presence flags.
- `spi_phy_ops` supplies write, enable, and disable callbacks to NDLC.
- `st_nci_spi_read` reads NDLC frames using a 4-byte minimum header and big-endian payload length.
- SPI, ACPI, and OF match tables bind ST21NFCB-compatible SPI devices.

## Control Flow

Probe allocates PHY state, maps ACPI reset GPIOs, obtains reset GPIO, reads `ese-present` and `uicc-present`, calls `ndlc_probe`, and requests a threaded IRQ. Enable toggles reset and enables IRQ when transitioning from unpowered. Disable masks IRQ. Write sends the skb through `spi_sync_transfer`; if bytes are simultaneously received on MISO, it wraps them in an skb and feeds them to `ndlc_recv`. IRQ handling checks hard-fault/power state, reads a frame, and passes successful skbs to NDLC.

## Dependencies

The file depends on SPI core APIs, GPIO descriptors, IRQ threading, ACPI/OF matching, sk_buffs, NCI frame constants, and shared ST-NCI/NDLC interfaces.

## Integration Points

It registers as a SPI driver with IDs such as `st_nci_spi` and `st21nfcb-spi`. Its PHY ops are consumed by `ndlc_probe`, which registers the shared NCI stack and secure-element support.

## Risks

SPI full-duplex write-side receive injection can feed NDLC frames while transmit state is still being processed, so queue ordering is important. Invalid frame length marks `hard_fault = 1`, changing later write/read behavior. IRQ enable state must match NDLC power state to avoid reads while off or missed frames after reset.

## Test/Build Signals

Build requires SPI, NFC NCI, GPIO, IRQ, and shared ST-NCI symbols. Runtime signals include reset toggling, NDLC registration, IRQ registration, successful SPI transfers, received frames reaching `ndlc_recv`, and clean NDLC removal on driver remove.
