# Research: sources/linux/drivers/nfc/nfcmrvl/fw_dnld.h

## Purpose
Defines the firmware download ABI and per-device download context for the Marvell NFC driver. It is the shared contract between the common NCI driver, firmware downloader implementation, and transport-specific configuration updates.

## Important APIs/data structures
The header defines firmware constants such as `NFCMRVL_FW_MAGIC`, proprietary NCI opcodes/connection IDs, helper packet formats, and retry flags. `struct nfcmrvl_fw` describes the firmware file header with reference clock, PHY, and bootrom/helper/firmware binary configs. `struct nfcmrvl_fw_binary_config` stores an image offset and transport-specific config union for UART baud/flow control, I2C clock, or SPI clock. `struct nfcmrvl_fw_dnld` stores active firmware state, selected binary config, offsets, chunk length, workqueue, skb queue, and timer.

## Control flow
The header itself has no executable flow, but its declarations drive the downloader lifecycle: initialize work resources, start by firmware name, queue incoming NCI frames during download, abort on teardown, and deinitialize resources.

## Dependencies
Depends on `<linux/workqueue.h>` and forward declarations of `struct nfcmrvl_private`. Its public functions also rely on NCI types through included users, especially `struct nci_dev` and `struct sk_buff`.

## Integration points
Included by `nfcmrvl.h`, making the download context part of `struct nfcmrvl_private`. The transport config structs are consumed by transport `.nci_update_config` callbacks after firmware/helper boot.

## Risks
The firmware file format is packed and directly cast from firmware bytes, so alignment, endian, and bounds assumptions are important. The union exposes a raw `void *config` member used as a generic address for transport callbacks, which makes type correctness dependent on the selected PHY.

## Test/build signals
Compile failures will surface if firmware layout fields drift from `fw_dnld.c` expectations. Runtime validation depends on firmware images carrying the correct magic, PHY, and offset/config records.
