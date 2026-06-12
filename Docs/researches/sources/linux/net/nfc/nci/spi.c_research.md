# Research: sources/linux/net/nfc/nci/spi.c

## Purpose
This file implements the NFC Controller Interface (NCI) SPI link layer helper used by NFC controller drivers. It wraps SPI transfers with the NCI SPI framing rules, optional CRC/ACK handling, allocation of `struct nci_spi`, and read/write helpers exported to device-specific drivers.

## Important APIs and Data Structures
- `nci_spi_send()` pushes a four-byte NCI SPI header, optionally appends CRC-CCITT, performs an optional hardware write handshake, sends the frame, and waits for ACK/NACK when CRC mode is enabled.
- `nci_spi_read()` performs the direct-read transaction, validates CRC in acknowledged mode, completes pending send waiters on ACK/NACK frames, sends ACK/NACK responses, and returns payload skbs to the caller.
- `nci_spi_allocate_spi()` allocates and initializes `struct nci_spi` with SPI device, NCI device, transfer delay, speed, ACK mode, and request completion.
- Internal helpers include `__nci_spi_send()`, `__nci_spi_read()`, `send_acknowledge()`, `nci_spi_check_crc()`, and `nci_spi_get_ack()`.
- Key constants are `NCI_SPI_DIRECT_WRITE`, `NCI_SPI_DIRECT_READ`, `NCI_SPI_HDR_LEN`, `NCI_SPI_CRC_LEN`, ACK/NACK values, `CRC_INIT`, and `NCI_SPI_SEND_TIMEOUT`.

## Control Flow
Transmit starts by reserving headroom via `skb_push()`, building the NCI SPI direct-write header, and adding CRC bytes when `NCI_SPI_CRC_ENABLED` is active. If a write-handshake completion is supplied, a zero-length transfer with chip-select change is issued before waiting up to one second. The real SPI transfer follows, and acknowledged mode waits on `nspi->req_completion`; timeout or NACK maps to `-EIO`.

Receive issues a two-stage SPI read: first a direct-read request and two-byte response header, then a second transfer for the advertised payload plus CRC length if needed. In CRC mode the response header is pushed back into the skb for CRC coverage, the CRC trailer is checked and trimmed, ACK/NACK bits are consumed from the header, and empty ACK-only frames are freed instead of returned.

## Dependencies
The code depends on the Linux SPI core (`spi_sync`, `spi_message`, `spi_transfer`), skb helpers, NCI allocation helpers (`nci_skb_alloc()`), completions, and CRC-CCITT. It includes `<net/nfc/nci_core.h>` for `struct nci_spi`, NCI timeout constants, and NCI SPI mode constants.

## Integration Points
Device-specific NCI-over-SPI drivers allocate `struct nci_spi` with `nci_spi_allocate_spi()`, pass outgoing NCI frames to `nci_spi_send()`, and call `nci_spi_read()` from their interrupt or threaded receive path when the controller signals data. Returned skbs are intended for the NCI core, while ACK-only traffic is handled entirely in this link layer.

## Risks
The send path assumes the skb has enough headroom for `NCI_SPI_HDR_LEN`; callers must allocate through the NCI helpers or otherwise reserve room. CRC mode has tight coupling between receive-side ACK completion and the outstanding transmit; missed reads or malformed ACK/NACK frames can turn into send timeouts. The read length is controller-provided, so allocation and SPI transfer sizes rely on a valid NCI SPI peer. Error paths free transmit skbs unconditionally, so callers must not reuse them after `nci_spi_send()`.

## Test and Build Signals
Build coverage comes from compiling the NCI SPI link layer with NFC/NCI SPI users and checking exported symbols resolve. Runtime signals include successful NCI command/data exchange over an SPI-attached controller, CRC-mode ACK/NACK behavior, timeout behavior when the hardware handshake never completes, and CRC-failure recovery sending NACK instead of delivering corrupt payloads.
