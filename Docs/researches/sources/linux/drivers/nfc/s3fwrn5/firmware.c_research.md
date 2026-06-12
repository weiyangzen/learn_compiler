# Research: sources/linux/drivers/nfc/s3fwrn5/firmware.c

## Purpose

This file implements the S3FWRN5 bootloader firmware update protocol. It parses firmware image metadata, exchanges bootloader command/data messages over the active PHY, compares firmware versions, authenticates update data with SHA1 plus signature material, writes sectors, and completes update mode.

## Important APIs/Data Structures

- `struct s3fwrn5_fw_info` tracks the selected firmware, image offsets, signature data, bootloader base address, sector size, parity bit, completion, and pending response skb.
- `struct s3fwrn5_fw_header` is the 4-byte bootloader message header used for commands, responses, and data packets.
- `s3fwrn5_fw_request_firmware`, `s3fwrn5_fw_setup`, `s3fwrn5_fw_check_version`, `s3fwrn5_fw_download`, `s3fwrn5_fw_cleanup`, and `s3fwrn5_fw_recv_frame` form the exported firmware API.
- Internal helpers send GET_BOOTINFO, ENTER_UPDATE_MODE, UPDATE_SECTOR, and COMPLETE_UPDATE_MODE messages.

## Control Flow

The core initializes firmware state with a firmware filename, requests the blob, and parses a fixed 44-byte image header into date, version, signature offsets/sizes, image offset, and sector count. Setup sends GET_BOOTINFO, maps supported hardware versions to a flash base address, stores sector size, and chooses normal or custom signature data depending on hardware version. Download hashes the image region with SHA1, enters update mode by sending hash and signature data, then iterates over all firmware sectors. Each sector write starts with UPDATE_SECTOR and then sends sixteen 256-byte data packets. Finally it sends COMPLETE_UPDATE_MODE. Incoming bootloader responses are delivered by `s3fwrn5_fw_recv_frame`, which stores the response skb and completes the waiter.

## Dependencies

The code depends on the firmware loader, `crypto/sha1.h`, completions, sk_buffs, and the shared `s3fwrn5_write` PHY abstraction. It uses NCI device metadata only for device logging and firmware request device context.

## Integration Points

`core.c` drives this file from NCI post-setup after switching the chip to firmware mode. Transport IRQ/read paths route firmware-mode frames to `s3fwrn5_fw_recv_frame`. The expected firmware blob is named by the caller, normally `sec_s3fwrn5_firmware.bin`.

## Risks

Image parsing trusts offsets and sizes after only checking the minimum header length; malformed firmware metadata can point outside the blob if not validated elsewhere. The update-sector loop assumes sectors are exactly sixteen 256-byte chunks, so unexpected bootloader sector sizes would be risky. Response ownership is guarded by `WARN_ON(fw_info->rsp)`, making duplicate responses an error path. Timeouts return `-ENXIO`, which may be hard to distinguish from transport silence.

## Test/Build Signals

Build requires `CRYPTO_LIB_SHA1` through Kconfig. Runtime signals include successful firmware request, bootinfo match, version comparison, "Firmware update: success" logging, and correct cleanup via `release_firmware`. Failure signals include unknown hardware version, bootloader response status other than success, update-sector errors, and timeout waiting for firmware responses.
