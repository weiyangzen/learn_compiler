# Research: sources/linux/drivers/nfc/s3fwrn5/i2c.c

## Purpose

This file implements the I2C transport for Samsung S3FWRN5 NCI controllers. It owns I2C probing, GPIO/clock resources, IRQ-driven reads, mode-specific frame parsing, and bus writes used by the shared S3FWRN5 core.

## Important APIs/Data Structures

- `struct s3fwrn5_i2c_phy` combines `struct phy_common`, the I2C client, optional clock, and an `irq_skip` flag.
- `i2c_phy_ops` provides the shared core with wake, mode, get-mode, and write callbacks.
- `s3fwrn5_i2c_read` reads either NCI headers or firmware headers depending on `common.mode`.
- The I2C driver table binds `S3FWRN5_I2C_DRIVER_NAME` and OF compatible `samsung,s3fwrn5-i2c`.

## Control Flow

Probe allocates PHY state, initializes cold mode, obtains `en` and `wake` GPIOs, enables an optional clock, calls `s3fwrn5_probe`, and requests a threaded IRQ. Mode changes run through `s3fwrn5_i2c_set_mode`, which calls common power control and marks the next IRQ to skip after a power transition. Writes clear `irq_skip`, send the skb through `i2c_master_send`, retry once after standby-like `-EREMOTEIO`, and verify full-length write. The IRQ thread checks mode, skips synthetic/power-transition IRQs when requested, reads a header, reads payload length from NCI or firmware format, and passes the assembled skb to `s3fwrn5_recv_frame`.

## Dependencies

The file depends on I2C core APIs, GPIO descriptors, optional clock handling, IRQ threading, delay helpers, the NFC NCI header format, firmware header format, and shared PHY/core headers.

## Integration Points

It registers as an I2C driver and delegates protocol logic to `s3fwrn5_probe` and `s3fwrn5_recv_frame`. Device tree supplies `en` and `wake` GPIOs plus optional clock. IRQ delivery is the receive path into the shared NCI/firmware core.

## Risks

The IRQ path ignores the return value from `s3fwrn5_i2c_read`, so malformed frames are dropped silently apart from lower-level errors. Header length and payload length are trusted after short-read checks; corrupted length can cause allocation pressure. The `irq_skip` flag is subtle and protects against spurious reads after mode changes, so changes around power sequencing can break first-frame delivery.

## Test/Build Signals

Build requires `NFC_NCI`, I2C, GPIO, and the shared S3FWRN5 core. Runtime signals include successful GPIO/clock acquisition, `s3fwrn5_probe` success, threaded IRQ registration, successful full-length I2C writes, and inbound frames reaching NCI or firmware handlers in the expected mode.
