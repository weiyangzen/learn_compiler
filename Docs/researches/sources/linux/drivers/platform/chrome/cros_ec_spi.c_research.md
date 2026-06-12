# Research: sources/linux/drivers/platform/chrome/cros_ec_spi.c

## Purpose

This file implements the SPI transport for ChromeOS EC devices. It handles chip-select timing, legacy and packet protocol framing, EC preamble scanning, transfer checksum validation, retry-worthy EC SPI markers, high-priority transfer execution, probe/remove, and power-management integration.

## Important APIs/Data Structures

- `struct cros_ec_spi` stores the SPI device, last-transfer timestamp, start/end message delays, and high-priority kthread worker.
- `do_cros_ec_pkt_xfer_spi()` implements protocol v3+ packet transfer.
- `do_cros_ec_cmd_xfer_spi()` implements legacy proto2 transfer.
- `cros_ec_pkt_xfer_spi()` and `cros_ec_cmd_xfer_spi()` queue those operations onto a FIFO-priority worker through `cros_ec_xfer_high_pri()`.
- `cros_ec_spi_receive_packet()` and `cros_ec_spi_receive_response()` scan SPI preamble bytes for `EC_SPI_FRAME_START` and read the remaining response.
- `terminate_request()` deasserts chip select and records `last_transfer_ns`.

## Control Flow

- Probe enables real-time SPI behavior, allocates private transport state and a `struct cros_ec_device`, reads optional DT transfer delays, assigns xfer callbacks, creates the high-priority worker, registers the EC core, and enables device wakeup.
- Each transfer first calls `cros_ec_prepare_tx()`, waits for `EC_SPI_RECOVERY_TIME_NS` if the previous transfer ended too recently, allocates a temporary RX buffer, and locks the SPI bus.
- The transmit phase sends `ec_dev->dout` while sampling RX bytes. Any `EC_SPI_PAST_END`, `EC_SPI_RX_BAD_DATA`, or `EC_SPI_NOT_READY` marker returns `-EAGAIN` for upper-layer retry handling.
- The receive phase repeatedly reads preamble chunks until it finds `EC_SPI_FRAME_START`, then reads the response payload in chunks capped at 256 bytes.
- Packet mode validates `struct ec_host_response`, EC result, data length, and additive checksum before copying payload to `ec_msg->data`.
- Legacy mode validates result byte, length byte, payload checksum, and copies response bytes.
- Remove unregisters the EC; suspend/resume call common EC PM helpers.

## Dependencies

- Linux SPI core, `spi_sync_locked()`, SPI bus locking, and SPI delay fields.
- Chrome EC protocol helpers and constants from platform headers.
- Common EC core functions from `cros_ec.h`.
- Kernel kthread worker and scheduler FIFO APIs.
- Device tree properties `google,cros-ec-spi-pre-delay` and `google,cros-ec-spi-msg-delay`.

## Integration Points

- The common EC core invokes this file's callbacks through `ec_dev->cmd_xfer` and `ec_dev->pkt_xfer`.
- `cros_ec_prepare_tx()` supplies the outgoing bytes and protocol-specific expected response sizes.
- Upper layers interpret `-EAGAIN` as a transient EC-not-ready condition.
- The SPI device interrupt line is stored in `ec_dev->irq` for the common EC interrupt path.

## Risks

- Timing is critical: too little CS recovery or scheduling latency can cause the EC to abort or return error markers.
- The high-priority worker blocks the caller until completion but depends on worker creation and FIFO scheduling succeeding.
- Preamble scanning and response-size calculations must stay aligned with EC firmware framing, otherwise checksum or timeout failures occur.
- The receive code rejects buffers smaller than `EC_MSG_PREAMBLE_COUNT` and caps individual transfers to 256 bytes, which can expose controller limitations.
- Reboot commands intentionally sleep after transfer, affecting callers that expect immediate return.

## Test/Build Signals

- Build signal is `module_spi_driver(cros_ec_driver_spi)` with OF match `google,cros-ec-spi` and SPI ID `cros-ec-spi`.
- Runtime logs report SPI transfer failures, EC timeouts, packet length violations, and checksum errors.
- Protocol tracepoints from `cros_ec_proto.c` show command activity over this transport.
