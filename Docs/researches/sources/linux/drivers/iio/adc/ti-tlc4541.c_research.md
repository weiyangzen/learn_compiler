# Research: sources/linux/drivers/iio/adc/ti-tlc4541.c

## Purpose

This SPI IIO driver supports TI TLC3541 and TLC4541 single-channel ADCs. It provides direct raw reads, triggered-buffer sampling, and scale from a VREF regulator, with channel resolution selected by variant.

## Important APIs/Data Structures

- `struct tlc4541_state` stores the SPI device, VREF regulator, reusable three-transfer conversion message, and DMA-aligned RX buffer.
- `struct tlc4541_chip_info` selects the channel table for TLC3541 or TLC4541.
- `tlc3541_channels` defines a 14-bit channel shifted by two bits; `tlc4541_channels` defines a full 16-bit channel.
- `tlc4541_info` exposes the direct-mode `read_raw` callback.
- `tlc4541_trigger_handler()` reuses the same SPI message for buffered capture.

## Control Flow

Probe allocates the IIO device, selects variant channels from the SPI ID, sends a one-byte reset/init write, builds a three-transfer SPI message, enables the `vref` regulator, sets up a triggered buffer, and registers the IIO device. The conversion message first clocks three bytes, waits for a small delay transfer, then reads two bytes of result data. Direct raw reads claim direct mode, run the SPI message, release direct mode, shift and mask the result according to the variant scan type, and return an integer sample. Buffered reads run the same SPI message and push the RX buffer with a timestamp.

## Dependencies

The driver depends on SPI, regulators, IIO direct mode, IIO triggered-buffer helpers, module device tables, and big-endian result handling.

## Integration Points

It binds to `ti,tlc3541` and `ti,tlc4541` via OF or SPI IDs. Userspace gets one voltage channel plus a timestamp channel when buffering is enabled. Board integration must provide `vref`.

## Risks

The source does not check the return value of the initial reset `spi_write()`. The conversion timing is encoded in the SPI message and is very small; controller behavior around delay-only transfers matters. Probe and remove use manual cleanup, so registration order must stay consistent. Direct reads and buffer reads share one RX buffer, with IIO direct-mode claiming used to avoid conflicts.

## Test/Build Signals

Build signals include SPI, regulator, and IIO triggered-buffer support. Runtime signals include successful VREF enable, raw reads at the expected 14- or 16-bit width, scale equal to VREF over `2^realbits`, triggered captures with timestamps, and clean regulator disable on removal or probe failure.

