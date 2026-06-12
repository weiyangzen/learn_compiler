# Research: sources/linux/drivers/nfc/s3fwrn5/core.c

## Purpose

This file is the shared NCI core for Samsung S3FWRN5-family NFC controllers. It registers an `nci_dev`, bridges transport-specific PHY operations into NCI open/close/send callbacks, and performs optional firmware and RF-register updates during NCI post-setup.

## Important APIs/Data Structures

- `S3FWRN5_NFC_PROTOCOLS` declares supported NFC protocols for NCI registration.
- `s3fwrn5_nci_ops` supplies `.open`, `.close`, `.send`, `.post_setup`, and proprietary NCI response handlers.
- `struct s3fwrn5_info` stores the NCI device, parent device, PHY ID, PHY ops, firmware state, and a mutex.
- `s3fwrn5_probe`, `s3fwrn5_remove`, and `s3fwrn5_recv_frame` are exported for I2C/UART transport modules.

## Control Flow

Transport probe calls `s3fwrn5_probe`, which allocates driver state, stores PHY callbacks, puts the chip in cold mode, allocates/registers an NCI device, and stores the firmware context's `ndev`. NCI open transitions from cold to NCI mode and asserts wake. NCI send serializes through `info->mutex`, verifies the device is in NCI mode, writes through the PHY, and consumes or frees the skb. Post-setup requests the firmware blob; if available, it enters firmware mode, checks bootloader information, downloads new firmware when version comparison requires it, updates RF register configuration in NCI mode, then cold-resets and reinitializes NCI core state. Received frames are routed to either `nci_recv_frame` or `s3fwrn5_fw_recv_frame` according to the current mode.

## Dependencies

The file depends on the Linux NFC NCI core, firmware helpers from `firmware.c`, proprietary RF configuration helpers from `nci.c`, and PHY abstractions declared in `s3fwrn5.h`.

## Integration Points

I2C and UART transports call `s3fwrn5_probe` with their bus-specific write, mode, and wake callbacks. NCI core invokes the registered ops. Firmware update integrates with `sec_s3fwrn5_firmware.bin`, `sec_s3fwrn5_rfreg.bin`, and manufacturer-specific version data from the NCI device.

## Risks

Mode transitions are central: a frame received in the wrong mode is dropped, and sends outside NCI mode return `-EINVAL`. Firmware update failures during post-setup can prevent NCI initialization. The send path frees caller skbs on error and consumes them on success, so ownership assumptions must match NCI core expectations.

## Test/Build Signals

Build signals include successful linkage of exported core symbols used by transport modules. Runtime signals include NCI device registration, successful open/close transitions, NCI core reset/init after firmware update, and expected logs for firmware absence, new firmware detection, RF-register update, or post-setup errors.
