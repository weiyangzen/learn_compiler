# Research: sources/linux/drivers/nfc/s3fwrn5/firmware.h

## Purpose

This header defines the S3FWRN5 bootloader firmware protocol contract shared by the core and firmware implementation.

## Important APIs/Data Structures

- Message type constants distinguish command, response, and data frames.
- Return-code constants encode bootloader outcomes such as invalid command, authentication failure, flash failure, and address/range errors.
- `struct s3fwrn5_fw_header` describes the common bootloader packet header.
- Command payload structures cover GET_BOOTINFO, ENTER_UPDATE_MODE, and UPDATE_SECTOR.
- `struct s3fwrn5_fw_image` stores parsed firmware blob metadata.
- `struct s3fwrn5_fw_info` is the mutable firmware-update context containing NCI device pointer, selected firmware data, selected signature, sector/base information, completion, response skb, and parity.

## Control Flow

The header itself has no runtime control flow. Its declarations support the sequence implemented in `firmware.c`: initialize, request firmware, query bootloader setup, compare versions, download sectors, clean up, and receive response frames.

## Dependencies

The types depend on kernel firmware, completion, sk_buff, NCI, and `NFC_FIRMWARE_NAME_MAXSIZE` declarations available through included or including files.

## Integration Points

`core.c` embeds `struct s3fwrn5_fw_info` in `struct s3fwrn5_info` and calls the declared helpers. `firmware.c` implements the declarations. Transport readers indirectly use `s3fwrn5_fw_recv_frame` through the shared frame router.

## Risks

The protocol structs are not annotated as packed except where the surrounding compiler ABI naturally lays them out; changes to field types or order would alter wire format. The header exposes only high-level helpers, so callers must still enforce chip mode and wake state before invoking firmware operations. The response pointer in `s3fwrn5_fw_info` has single outstanding-response semantics.

## Test/Build Signals

Build signals include successful inclusion from both `s3fwrn5.h` and `firmware.c` without incomplete type errors. Firmware update tests should validate header sizes, command constants, response routing, and that version/download helpers are visible to the core module.
