# Research: sources/linux/include/uapi/linux/virtio_spi.h

## Purpose
Defines the virtio SPI controller ABI, including controller capabilities and per-transfer request/result headers.

## Important APIs/data structures
Exports SPI mode flags, capability fields in `struct virtio_spi_config`, dual/quad/octal transfer capability flags, mode-function support flags, `struct spi_transfer_head`, `struct spi_transfer_result`, and result status codes.

## Control flow
A driver reads controller limits and supported modes from config, builds transfer headers with chip select, mode, speed, delays, word width, and transfer lengths, submits TX/RX buffers, and reads completion status from the result struct.

## Dependencies
Includes `linux/types.h`, `linux/virtio_config.h`, `linux/virtio_ids.h`, and `linux/virtio_types.h`.

## Integration points
Used by SPI controller drivers, SPI client devices inside guests, and VMM device models emulating SPI buses.

## Risks
Mode capability negotiation must prevent unsupported CPOL/CPHA/chip-select semantics. Transfer length and delay fields can misdrive devices if endian or unit assumptions are wrong.

## Test/build signals
Runtime tests should cover mode negotiation, full-duplex and half-duplex transfers, chip select behavior, speed limits, delay fields, and error status propagation.
